# GitHub-API-explorer-fetch-wrapper-bilan-
api-client.js (Universal Fetch Wrapper: Timeout, Retry, Headers, Rate Limit)
JavaScript
export class ApiClient {
    constructor(baseURL = 'https://api.github.com', token = '') {
        this.baseURL = baseURL;
        this.token = token;
    }

    async request(endpoint, options = {}) {
        const {
            retries = 3,
            retryDelay = 1000,
            timeout = 10000,
            headers = {},
            ...fetchOptions
        } = options;

        const url = endpoint.startsWith('http') ? endpoint : `${this.baseURL}${endpoint}`;
        
        const defaultHeaders = {
            'Accept': 'application/vnd.github.v3+json',
            ...headers
        };

        if (this.token) {
            defaultHeaders['Authorization'] = `Bearer ${this.token}`;
        }

        let attempt = 0;

        while (attempt < retries) {
            attempt++;
            const controller = new AbortController();
            const timeoutId = setTimeout(() => controller.abort(), timeout);

            try {
                const response = await fetch(url, {
                    ...fetchOptions,
                    headers: defaultHeaders,
                    signal: controller.signal
                });

                clearTimeout(timeoutId);

                // Rate limit headerlarini tahlil qilish
                this.parseRateLimits(response.headers);

                if (!response.ok) {
                    if (response.status === 403 || response.status === 429) {
                        throw new Error(`Rate limit oshdi yoki bloklandi (Status: ${response.status})`);
                    }
                    if (response.status === 404) {
                        throw new Error(`Resurs topilmadi (404): ${url}`);
                    }
                    throw new Error(`HTTP Xatolik: ${response.status} ${response.statusText}`);
                }

                // Agar JSON bo'lmasa (masalan, toza response)
                const contentType = response.headers.get('content-type');
                if (contentType && contentType.includes('application/json')) {
                    const data = await response.json();
                    return { data, headers: response.headers };
                }

                return { data: await response.text(), headers: response.headers };

            } catch (error) {
                clearTimeout(timeoutId);

                const isAbort = error.name === 'AbortError';
                const errorMessage = isAbort ? `⏱️ Timeout: So'rov ${timeout}ms ichida bajarilmadi` : error.message;

                if (attempt >= retries || isAbort) {
                    throw new Error(`API so'rovi muvaffaqiyatsiz [${attempt}-urinish]: ${errorMessage}`);
                }

                console.warn(`⚠️ Xato: "${errorMessage}". Qayta urinish (${attempt}/${retries})...`);
                await new Promise(res => setTimeout(res, retryDelay * attempt));
            }
        }
    }

    parseRateLimits(headers) {
        const limit = headers.get('x-ratelimit-limit');
        const remaining = headers.get('x-ratelimit-remaining');
        const reset = headers.get('x-ratelimit-reset');

        if (limit && remaining) {
            const resetDate = new Date(reset * 1000).toLocaleTimeString();
            if (Number(remaining) < 10) {
                console.warn(`⚠️ OGOHLANTIRISH: GitHub Rate limit tugab bormoqda! Qoldi: ${remaining}/${limit}. Yangilanish vaqti: ${resetDate}`);
            }
        }
    }
}
github-service.js (GitHub Metodlari va Async Generator Pagination)
JavaScript
import { ApiClient } from './api-client.js';

export class GitHubService {
    constructor(token) {
        this.client = new ApiClient('https://api.github.com', token);
    }

    // 1. User profile olish
    async getUserProfile(username) {
        const { data } = await this.client.request(`/users/${username}`);
        return {
            username: data.login,
            name: data.name,
            bio: data.bio,
            publicRepos: data.public_repos,
            followers: data.followers,
            following: data.following,
            company: data.company,
            location: data.location
        };
    }

    // 2. Repo statistikasi (stars, forks, languages)
    async getRepoStats(username, repoName) {
        const { data } = await this.client.request(`/repos/${username}/${repoName}`);
        return {
            name: data.name,
            stars: data.stargazers_count,
            forks: data.forks_count,
            openIssues: data.open_issues_count,
            language: data.language || 'Ko\'rsatilmagan',
            defaultBranch: data.default_branch,
            sizeKb: data.size
        };
    }

    // 3. Pagination bilan barcha repolarni olish (Async Generator)
    async *listUserReposGenerator(username, perPage = 30) {
        let page = 1;
        while (true) {
            const endpoint = `/users/${username}/repos?per_page=${perPage}&page=${page}&sort=updated`;
            const { data } = await this.client.request(endpoint);

            if (!data || data.length === 0) {
                break;
            }

            for (const repo of data) {
                yield {
                    name: repo.name,
                    stars: repo.stargazers_count,
                    language: repo.language,
                    updatedAt: repo.updated_at
                };
            }

            if (data.length < perPage) {
                break; // Oxirgi sahifa
            }
            page++;
        }
    }
}
app.js (CLI Demo va Natijalarni Chiroyli Jadvalda chiqarish)
JavaScript
import { GitHubService } from './github-service.js';

// Tokenni muhitdan yoki to'g'ridan-to'g'ri berish
const TOKEN = process.env.GITHUB_TOKEN || ''; 
const github = new GitHubService(TOKEN);

// CLI Arguments (masalan: node app.js torvalds)
const targetUser = process.argv[2] || 'torvalds';

async function runCLI() {
    console.log(`\n🔍 GitHub Explorer ishga tushdi. Foydalanuvchi: "${targetUser}"...\n`);

    try {
        // --- 1. User Profile ---
        console.log("👤 Profil ma'lumotlari yuklanmoqda...");
        const profile = await github.getUserProfile(targetUser);
        
        console.table({
            "Foydalanuvchi": profile.username,
            "Ism": profile.name || 'Noma\'lum',
            "Bio": profile.bio || 'Yo\'q',
            "Public Repos": profile.publicRepos,
            "Followers": profile.followers,
            "Joylashuv": profile.location || 'Ko\'rsatilmagan'
        });

        // --- 2. Repo Statistika Misoli (Biror mashhur reposi uchun) ---
        if (targetUser === 'torvalds') {
            console.log("\n📊 Maxsus repo statistikasi (torvalds/linux):");
            const linuxStats = await github.getRepoStats('torvalds', 'linux');
            console.table(linuxStats);
        }

        // --- 3. Async Generator orqali Pagination (Barcha repolar) ---
        console.log(`\n📚 Repolar ro'yxati sahifalab yuklanmoqda (Async Generator)...`);
        
        const reposTableData = [];
        let count = 0;
        
        // Generator yordamida iteratsiya qilish
        for await (const repo of github.listUserReposGenerator(targetUser, 10)) {
            count++;
            reposTableData.push({
                "№": count,
                "Repozitoriy": repo.name,
                "Yulduzlar ⭐": repo.stars,
                "Til": repo.language || '-',
                "Oxirgi Yangilanish": repo.updatedAt.split('T')[0]
            });

            // Demo uchun faqat birinchi 15 tasini ko'rsatamiz
            if (count >= 15) {
                console.log("ℹ️ (Demo cheklovi: Faqat dastlabki 15 ta repo ko'rsatildi)");
                break;
            }
        }

        console.table(reposTableData);
        console.log("\n✅ Barcha amallar muvaffaqiyatli yakunlandi!");

    } catch (error) {
        console.error("\n❌ Xatolik yuz berdi:", error.message);
    }
}

runCLI();
