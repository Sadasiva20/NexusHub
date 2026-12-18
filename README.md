# NexusHub: Collaborative Developer Platform

## Project Description

NexusHub is a collaborative developer platform designed to help developers work together in a shared development environment. Inspired by tools like Figma and Google Docs, it combines real-time code editing, collaborative development features, AI-assisted coding support, and live previews.

The platform uses Supabase Realtime to synchronize editor activity between users and integrates Google Gemini through the Vercel AI SDK to provide AI-powered code suggestions and assistance. It also includes Storyblok integration for component schema management, allowing developers to work with structured content and explore collaborative schema development workflows.

## Goals

- Provide a shared development environment for collaborative code editing.
- Synchronize code changes and user activity between collaborators in real time.
- Support AI-assisted code suggestions, explanations, and improvements.
- Provide a live preview environment for reviewing code changes.
- Integrate with Storyblok for component schema management.
- Support common development workflows, including file management, code history, and editing operations.
- Provide an accessible, responsive interface with a modern development experience.

## Technologies Used

- **Frontend:** Next.js, React, Tailwind CSS, JavaScript
- **Real-Time Collaboration:** Supabase Realtime
- **Backend:** Next.js API Routes, Node.js
- **AI Integration:** Vercel AI SDK, Google Gemini
- **Content Management Integration:** Storyblok Management API
- **Development Tools:** ESLint, PostCSS, Git, Vercel

## Features

### Implemented Features

- Collaborative code editor with real-time synchronization through Supabase Realtime.
- Live collaborator presence and cursor position tracking.
- AI-assisted code suggestions and development support using Google Gemini.
- Live preview functionality for reviewing code changes.
- Code editing operations, including undo/redo and local history management.
- File management and editor navigation.
- Storyblok API integration for component management.

### Partial / In Development

- Expanded schema versioning and rollback capabilities.
- Additional authentication and user-session management.
- Enhanced collaborative editing and synchronization.

### Future Enhancements

- Natural-language-driven AI development assistance.
- Advanced multi-user editing and conflict resolution.
- React Native preview support.
- VS Code extension and additional Storyblok tooling integrations.

## Project Structure

```text
nexushub/
├── public/                # Static assets (SVGs, icons)
├── components/            # React components (Interface, Feature, Grid, etc.)
├── lib/                   # Utility libraries (Supabase client)
├── pages/                 # Next.js pages and API routes
│   ├── api/               # Next.js API routes
│   │   ├── ai.js          # Google Gemini API integration
│   │   └── storyblok.js   # Storyblok Management API integration
│   ├── _app.js            # Next.js app component
│   └── index.js           # Main application page
├── styles/                # Global CSS styles
├── utils/                 # Utility functions (undoRedo, versionManager)
├── README.md              # Project documentation
├── package.json           # Project dependencies and scripts
├── tsconfig.json          # TypeScript configuration
├── eslint.config.mjs      # ESLint configuration
├── postcss.config.mjs     # PostCSS configuration
├── next.config.ts         # Next.js configuration
└── TODO.md                # Development task tracking
```

## Getting Started

### Prerequisites

- Node.js version 18 or higher.
- npm.
- A Supabase project for real-time collaboration.
- A Google Generative AI API key for AI-assisted development features.

Storyblok credentials and CLI access are needed only when using the corresponding Storyblok integration and workflows.

### Setup Instructions

#### 1. Clone the Repository

```bash
git clone https://github.com/Sadasiva20/NexusHub.git
cd NexusHub
```

#### 2. Install Dependencies

```bash
npm install
```

#### 3. Configure Environment Variables

Create a `.env.local` file in the project root.

Add the configuration required for the integrations you intend to use:

```env
# Google Gemini AI
GOOGLE_GENERATIVE_AI_API_KEY=your_google_generative_ai_api_key

# Supabase
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key

# Storyblok (required for Storyblok integration)
STORYBLOK_ACCESS_TOKEN=your_storyblok_access_token
STORYBLOK_MANAGEMENT_TOKEN=your_management_token
STORYBLOK_SPACE_ID=your_space_id
STORYBLOK_OAUTH_TOKEN=your_oauth_token
```

**Environment variable descriptions:**

- `GOOGLE_GENERATIVE_AI_API_KEY`: API key for Google Generative AI to enable AI-assisted development.
- `NEXT_PUBLIC_SUPABASE_URL`: URL of your Supabase project.
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`: Supabase anonymous/public key used by the client.
- `STORYBLOK_ACCESS_TOKEN`: Access token for the Storyblok integration.
- `STORYBLOK_MANAGEMENT_TOKEN`: Management API token for Storyblok operations.
- `STORYBLOK_SPACE_ID`: Unique identifier for your Storyblok space.
- `STORYBLOK_OAUTH_TOKEN`: OAuth token for the corresponding Storyblok workflow.

Do not commit `.env.local` or expose API credentials in source code.

#### 4. Start the Development Server

```bash
npm run dev
```

The application should be available at:

```text
http://localhost:3000
```

#### 5. Test Real-Time Collaboration

Open the application in multiple browser windows or tabs to test collaborative functionality. Changes and collaborator activity should synchronize through Supabase Realtime when the application is correctly configured.

### Troubleshooting

- **Supabase errors:** Verify the Supabase project URL and anonymous key in `.env.local`.
- **AI functionality errors:** Verify that the Google Generative AI API key is valid and that the configured model is available.
- **Storyblok errors:** Verify the Storyblok tokens and space ID.
- **Dependency errors:** Run `npm install` to ensure the project dependencies are installed.
- **Type-checking errors:** Run `npm run type-check` if the script is available in the project configuration.

## AI-Powered Development Assistance

NexusHub integrates the Vercel AI SDK with Google Gemini to provide AI-assisted development capabilities within the code editor.

The AI integration supports development tasks such as:

- Explaining code and its functionality.
- Suggesting code improvements and optimizations.
- Identifying potential bugs and implementation issues.
- Generating comments and documentation.
- Providing suggestions for improving code readability and maintainability.

### AI Configuration

The AI integration uses Google Gemini through the Vercel AI SDK.

Configure the following environment variable in `.env.local`:

```env
GOOGLE_GENERATIVE_AI_API_KEY=your_google_generative_ai_api_key
```

The AI functionality requires a valid API key and a properly configured API integration.

## Storyblok Integration

NexusHub includes integration with Storyblok, a headless content management system, for working with component schemas and structured content.

The integration uses the Storyblok Management API and associated development tools to support component management and schema-related workflows.

### How Storyblok Is Used in the Project

- **Configuration:** The `storyblok.config.js` file configures the connection to a Storyblok space, including relevant tokens and component directories.
- **API Integration:** The `pages/api/storyblok.js` route provides an interface for Storyblok Management API operations.
- **Component Structure:** Storyblok-related components can use its React SDK to support editable content and visual editing workflows.
- **CLI Tools:** Storyblok CLI commands support component synchronization and schema management workflows.
- **Collaboration:** Supabase Realtime provides the collaboration infrastructure for synchronized editor activity.

### Storyblok Setup

To use the Storyblok integration:

1. Create a Storyblok account.
2. Set up a Storyblok space.
3. Obtain the required API credentials.
4. Configure the Storyblok environment variables in `.env.local`.
5. Install the Storyblok CLI if the relevant CLI workflows are needed:

```bash
npm install -g storyblok-cli
```

6. Authenticate with Storyblok:

```bash
npm run sb:login
```

Follow the CLI prompts to authenticate.

## Storyblok Developer Workflows

NexusHub includes documented Storyblok CLI workflows for component management and schema development.

### CLI Commands

The following commands are intended for the corresponding Storyblok workflows:

| Command | Purpose |
|---|---|
| `npm run sb:login` | Authenticate with Storyblok. |
| `npm run sb:pull` | Pull components from a Storyblok space. |
| `npm run sb:push` | Push local component changes to Storyblok. |
| `npm run sb:migrate` | Generate migration files for schema changes. |
| `npm run sb:validate` | Validate component schemas. |
| `npm run sync-schemas` | Synchronize schemas and run validation checks. |
| `npm run deploy-schemas` | Validate and push schemas. |
| `npm run auto-sync` | Run the configured synchronization workflow. |

These commands depend on the corresponding scripts and Storyblok configuration being present in `package.json`.

### Development Quality Checks

The project also documents the following development tools and workflows:

- **Linting:** ESLint for code-quality checks.
- **Type Checking:** `npm run type-check` for TypeScript checks.
- **Pre-commit Hooks:** Husky and lint-staged for configured commit-time checks.
- **Automated Checks:** `npm test` for the checks configured in the project.

### Workflow Examples

**Synchronize Components**

```bash
npm run sync-schemas
```

**Validate and Deploy Schemas**

```bash
npm run deploy-schemas
```

**Generate a Schema Migration**

```bash
npm run sb:migrate
```

The availability and behavior of these workflows depend on the scripts and configuration included in the repository.

## Future Development

Potential improvements for NexusHub include:

- More advanced real-time collaborative editing and conflict resolution.
- Expanded authentication and user-session management.
- Improved AI-assisted code suggestions and review workflows.
- Enhanced schema versioning and rollback capabilities.
- Additional developer integrations and editor extensions.
- Expanded testing and validation coverage.

