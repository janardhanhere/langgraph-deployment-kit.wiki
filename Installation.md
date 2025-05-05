# Installation Guide

## Prerequisites
- Python 3.11 or higher
- Node.js (for React frontend)
- Optional: Langfuse account for analytics

## Backend Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/langgraph-deployment-kit.git
   cd langgraph-deployment-kit
   ```

2. Install dependencies:
   ```bash
   pip install -e .
   ```

3. Set up environment variables:
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

## Frontend Installation

If you want to use the React components:

```bash
npm install agent-react-hook
```

See the [React Integration](./React-Integration) guide for more details.