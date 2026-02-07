# 🔗 SkillChain

> **Blockchain Verified Micro-Credentials for Skills-Based Hiring**

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue)
![Node.js](https://img.shields.io/badge/Node.js-20.0-green)
![Express](https://img.shields.io/badge/Express-4.18-gray)
![MongoDB](https://img.shields.io/badge/MongoDB-8.0-green)
![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)

**SkillChain** is a cutting-edge Web3 platform designed to bridge the gap between academic learning and industry requirements. By leveraging blockchain technology (SBTs - Soulbound Tokens), we enable students to earn immutable, verifiable credentials through rigorous project-based assessments.

---

## 🏗️ System Architecture

The platform operates on a sophisticated verified-credential pipeline:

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

## 🌟 Key Features

### 🎓 For Students
- **Project-Based Validation**: Submit your GitHub repositories to prove your actual coding skills.
- **Instant Feedback**: Automated verification engine validates your code quality and structure.
- **Blockchain Credentials**: Earn Soulbound Tokens (SBTs) that act as permanent, tamper-proof proof of your skills.

### 🏢 For Employers
- **Verified Talent Pool**: Access a curated list of candidates with cryptographically verified skills.
- **Direct Access**: Unlock full profiles and contact superior talent directly.
- **Skill-Specific Search**: Filter candidates by granular technical competencies (e.g., "React Advanced", "Node.js API").

### 🛡️ Core Technology
- **Admin Dashboard**: Comprehensive pipeline for manual review and approval of submissions.
- **IPFS Integration**: Decentralized storage for certificate metadata ensuring data longevity.
- **Security First**: JWT Authentication, Rate Limiting, Helmet security headers, and Zod validation.

---

## 🛠️ Technology Stack

| Component | Technology | Description |
|-----------|------------|-------------|
| **Runtime** | Node.js 20+ | High-performance Javascript runtime |
| **Language** | TypeScript | Strict type safety and modern features |
| **Framework** | Express.js | Robust REST API framework |
| **Database** | MongoDB | Flexible document storage for complex data |
| **Blockchain** | Simulation / EVM | Custom SHA256 simulation layer for hash verification |
| **Storage** | Pinata (IPFS) | Decentralized certification storage |
| **Docs** | Swagger/OpenAPI | Interactive API documentation |

---

## 🚀 Getting Started

### Prerequisites
- Node.js v20 or higher
- MongoDB (Local or Atlas)
- npm / yarn

### Installation

1.  **Clone the repository**
    ```bash
    git clone https://github.com/atharvaaa10/Skill-Chain.git
    cd skillchain
    ```

2.  **Backend Setup**
    Install dependencies and configure the environment:
    ```bash
    npm install
    cp .env.example .env
    ```
    *Update `.env` with your credentials (see Configuration section).*

3.  **Seed Database**
    Populate the database with initial skills and users:
    ```bash
    npm run seed
    ```

4.  **Start the Backend**
    ```bash
    npm run dev
    ```
    The API will be available at `http://localhost:3000`.

5.  **Frontend Setup**
    Open a new terminal and run:
    ```bash
    cd frontend
    npm install
    npm run dev
    ```
    The UI will be available at `http://localhost:5173`.

---

## ⚙️ Configuration

| Variable | Description | Required |
|----------|-------------|---------|
| `PORT` | API Server Port | `3000` |
| `MONGODB_URI` | MongoDB Connection String | Yes |
| `JWT_SECRET` | Secret for signing tokens | Yes |
| `PINATA_API_KEY` | Pinata IPFS API Key | Yes |
| `PINATA_SECRET_API_KEY` | Pinata IPFS Secret Key | Yes |
| `GITHUB_TOKEN` | GitHub API Token (Higher limits) | Optional |

---

## 📖 API Documentation

We provide a full Swagger UI for interactive API exploration.

👉 **[Access Swagger Documentation](http://localhost:3000/api-docs)**

### Core Endpoints

#### Authentication
- `POST /api/auth/register` - Create a new account
- `POST /api/auth/login` - Authenticate and get JWT

#### Submissions
- `POST /api/submissions` - Submit a repository for verification (Student)
- `GET /api/submissions/my` - View submission history

#### Verification
- `GET /api/verify/:credentialId` - Publicly verify a credential hash

---

## 🚢 Deployment

### Deploy to Render/Railway/Vercel

1.  **Fork/Clone** this repository.
2.  **Connect** your GitHub account to your hosting provider.
3.  **Set Environment Variables** in the dashboard project settings.
4.  **Backend Build Command**: `npm install && npm run build`
5.  **Frontend Build Command**: `cd frontend && npm install && npm run build`

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1.  Fork the project
2.  Create your feature branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
