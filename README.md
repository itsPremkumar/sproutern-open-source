# Sproutern

![Sproutern Banner](public/logo.png)

<!-- Ensure this path is correct or use a placeholder if not sure -->

**Sproutern** is a comprehensive, AI-powered platform designed to empower students, freshers, and
professionals in their career journeys. Leveraging modern technologies like Next.js, Firebase, and
Genkit AI, Sproutern provides a massive ecosystem of tools, resources, and educational content.

---

## 🚀 Key Features

- **200+ Professional Tools**: A vast collection of tools for developers, designers, and career
  seekers (located in `src/app/tools`).
- **180+ Educational Games**: Interactive games designed to make learning engaging (located in
  `src/app/games`).
- **AI-Powered Career Suite**:
  - **Resume Optimizer**: AI-driven analysis and optimization of resumes.
  - **Cold Email Generator**: Templates and AI generation for outreach.
  - **SOP Outline Generator**: Assistance in drafting Statements of Purpose.
  - **Interview Preparation**: Extensive questions and resources.
- **Career Roadmaps**: Detailed paths for various tech and non-tech roles.
- **PSEO Engine**: Programmatic SEO capabilities for massive content reach.
- **Community & Resources**: Extensive blogs, company guides, and global career guides.

---

## 🛠️ Technology Stack

- **Framework**: [Next.js 16 (App Router)](https://nextjs.org/)
- **Backend**: [Firebase](https://firebase.google.com/) (Auth, Firestore, Storage, Hosting)
- **AI Engine**: [Google Genkit AI](https://firebase.google.com/docs/genkit)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) &
  [Vanilla CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
- **UI Components**: [Shadcn UI](https://ui.shadcn.com/) & [Radix UI](https://www.radix-ui.com/)
- **Animations**: [Framer Motion](https://www.framer.com/motion/)
- **State Management**: React Hooks & Firebase SDK

---

## 🚦 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+ recommended)
- [Yarn](https://yarnpkg.com/) or `npm`

### Installation

1. **Clone the repository**:

   ```bash
   git clone https://github.com/sproutern/sproutern.git
   cd sproutern
   ```

2. **Install dependencies**:

   ```bash
   yarn install
   # or
   npm install
   ```

3. **Environment Setup**: Copy `.env.example` to `.env.local` and fill in your Firebase credentials:

   ```bash
   cp .env.example .env.local
   ```

4. **Run the development server**:
   ```bash
   npm run dev
   ```
   Open [http://localhost:9002](http://localhost:9002) (default port as per `package.json`) to see
   the result.

---

## 📁 Project Structure

```text
├── .agent/              # AI Agent configurations
├── public/              # Static assets (images, icons, etc.)
├── scripts/             # PSEO and maintenance scripts
├── src/
│   ├── ai/              # Genkit AI flows and configurations
│   ├── app/             # Next.js App Router (Pages & API)
│   ├── components/      # Reusable UI components
│   ├── content/         # Markdown content for blogs
│   ├── hooks/           # Custom React hooks
│   ├── lib/             # Utility functions and shared logic
│   └── types/           # TypeScript type definitions
└── tests/               # E2E and unit tests
```

---

## 🧪 Scripts

- `npm run dev`: Start development server on port 9002.
- `npm run build`: Build the production application.
- `npm run lint`: Run ESLint for code quality.
- `npm run test`: Execute Jest unit tests.
- `npm run content:daily`: Run daily PSEO content generation scripts.

---

## 🤝 Contributing

We welcome contributions! Please feel free to submit a Pull Request.

## 📄 License

This project is private and proprietary. Contact the project owner for licensing information.
