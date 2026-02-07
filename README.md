# 🔗 SkillChain

> **Decentralized, Verified, and Unstoppable Micro-Credentials.**

![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue)
![Node.js](https://img.shields.io/badge/Node.js-20.0-green)
![Express](https://img.shields.io/badge/Express-4.18-gray)
![MongoDB](https://img.shields.io/badge/MongoDB-8.0-green)
![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)

**SkillChain** is a next-generation Web3 platform that transforms project-based achievements into soulbound tokens (SBTs). By bridging GitHub contributions with on-chain verification, we provide a trustless layer for skills-based hiring.

---

## 🏗 System Architecture

The SkillChain ecosystem coordinates automated analysis, decentralized storage, and blockchain finality to ensure credential integrity.

```mermaid
graph TD
    A[Student] -->|Submit Repo| B(API Gateway)
    B -->|Validate| C{Submission Engine}
    C -->|Analyze| D[GitHub Verification Service]
    D -->|Score Code| E[Scoring Algorithm]
    E -->|Result| C
    C -->|Store IPFS| F[IPFS Storage]
    F -->|CID| G[Blockchain Simulation]
    G -->|Mint SBT| H[Verifiable Credential]
    I[Employer] -->|Search| H
```

---

## ✨ Core Pillars

### 🛡 Verifiable Integrity
Every credential is backed by a SHA-256 hash of its metadata, stored on IPFS, and timestamped on the blockchain. No more fake certificates.

### 🌐 Decentralized Identity
Credentials are issued as **Soulbound Tokens (SBTs)**. They are non-transferable, permanent records of achievement tied to the student's digital identity.

### 💼 Career Accelerator
Employers use advanced filters to find candidates with proven skills. Our "Unlock" mechanism ensures that profile views are intentional and value-driven.

---

## 🛠 Technology Stack

| Component | Technology | Description |
|-----------|------------|-------------|
| **Runtime** | Node.js 20+ | High-performance Javascript runtime |
| **Language** | TypeScript | Strict type safety and modern features |
| **Framework** | Express.js | Robust REST API framework |
| **Database** | MongoDB | Flexible document storage for complex data |
| **Blockchain** | Simulation / EVM | Custom SHA256 simulation layer for hash verification |
| **Storage** | IPFS (Web3.Storage) | Decentralized certification storage |
| **Docs** | Swagger/OpenAPI | Interactive API documentation |

---

## 🚀 Quick Launch

### Backend
```bash
# 1. Install & Setup
npm install
cp .env.example .env

# 2. Initialize
npm run seed

# 3. Launch
npm run dev
```

### Frontend
```bash
cd frontend
npm install
npm run dev
```

The API will be available at `http://localhost:3000` and the Frontend at `http://localhost:5173`.

---

## 📖 API Documentation

The platform features a fully documented REST API with Swagger UI integration.

**Standard Host:** `http://localhost:3000/api-docs`

| Feature | Endpoint | Capability |
| :--- | :--- | :--- |
| **Auth** | `/api/auth` | JWT-based Secure Identity |
| **Verify** | `/api/verify` | Trustless Credential Validation |
| **Employer** | `/api/employer`| Talent Discovery & Profile Unlocks |
| **Skills** | `/api/skills` | Standardized Skill Catalog |

---

## 🚢 Deployment

### Deploy to Render/Railway/Vercel

1.  **Fork/Clone** this repository.
2.  **Connect** your GitHub account to your hosting provider.
3.  **Set Environment Variables** in the dashboard project settings.
4.  **Backend Build Command**: `npm install && npm run build`
5.  **Frontend Build Command**: `cd frontend && npm install && npm run build`

---

## 🤝 Contributing & License

SkillChain is built with ❤️ for the developer community. Distributed under the **MIT License**.

> [!TIP]
> Use the `/api/health` endpoint to monitor system status in real-time.
