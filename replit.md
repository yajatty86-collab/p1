# Farmer Genius - Smart Solutions for Modern Farmers

## Overview

Farmer Genius is a comprehensive web-based platform designed to empower farmers with AI-powered tools, government scheme information, and agricultural knowledge. The application provides a multilingual interface (English and Hindi) to serve Indian farmers with modern farming techniques, fertilizer quality checks, crop rotation guidance, and access to government agricultural schemes.

The platform features an AI assistant powered by OpenAI/OpenRouter APIs that provides personalized farming advice and answers farmer queries in real-time. The application is designed to increase farming productivity by up to 40% through comprehensive farming solutions and expert guidance.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Static Website Design**
- Pure HTML/CSS/JavaScript implementation without frontend frameworks
- Multi-page application with separate HTML files for each major section (tools, schemes, modern farming, knowledge hub, settings)
- Responsive design using CSS Grid and Flexbox for mobile-first approach
- Custom CSS variables for theming support (light/dark mode)
- FontAwesome icons and Google Fonts (Roboto, Montserrat) for typography

**Navigation System**
- Auto-hiding navigation with timeout-based visibility
- Mobile-responsive hamburger menu
- Active link highlighting based on current page
- Multi-language support through data attributes (data-en, data-hi)

**Knowledge Hub Structure**
- Dedicated pages for specific farming topics:
  - Organic farming (knowledge-organic.html)
  - Crop rotation (knowledge-rotation.html)
  - Soil and climate (knowledge-soil-climate.html)
  - Sustainable farming (knowledge-sustainable.html)
  - Fertilizer quality checks (knowledge-fertilizer.html)

**Design Rationale**: The static site approach was chosen for simplicity, fast loading times, and ease of deployment without requiring complex build processes. This makes the application accessible even in areas with limited internet connectivity.

### Backend Architecture

**Dual Server Configuration**
- **Development Server** (server.js): Node.js HTTP server for local development
- **Production Deployment** (Vercel): Serverless function architecture for scalability

**AI Chat Integration**
- Serverless function endpoint at `/api/chat.js`
- OpenAI SDK configured to use OpenRouter as base URL
- Support for Mistral models through OpenRouter proxy
- Async/await pattern for handling chat completions

**Rate Limiting & Security**
- In-memory rate limiting (10 requests per 60-second window per IP)
- Request size validation (max 10KB)
- IP-based tracking with proxy header support (X-Forwarded-For)
- CORS headers configured for cross-origin requests

**Design Rationale**: The serverless architecture provides automatic scaling and cost efficiency, while the dual server setup allows for local development without cloud dependencies. Rate limiting protects against abuse while maintaining reasonable access for legitimate users.

### State Management

**Client-Side Storage**
- Browser localStorage for user preferences (language, theme)
- No session management or cookies required
- Stateless API calls to backend services

**Design Rationale**: Avoiding server-side sessions reduces complexity and allows the application to scale horizontally without session synchronization concerns.

### Internationalization (i18n)

**Multi-Language Support**
- Data attribute-based translations (data-en, data-hi)
- Client-side language switching without page reload
- Support for English and Hindi languages targeting Indian farmers

**Design Rationale**: The data attribute approach provides simple translation management without requiring complex i18n libraries, reducing bundle size and improving performance.

## External Dependencies

### AI Services
- **OpenAI SDK** (v5.23.0+): Primary library for AI chat integration
- **OpenRouter API**: Proxy service for accessing Mistral AI models
  - Base URL: https://openrouter.ai/api/v1
  - Requires OPENAI_API_KEY environment variable
  - Provides access to multiple LLM providers through unified interface

### CDN Dependencies
- **Google Fonts**: Roboto and Montserrat font families
- **FontAwesome 6.4.0**: Icon library for UI elements
- **CDN Delivery**: All external assets loaded via CDN for performance

### Deployment Platform
- **Vercel**: Serverless hosting platform
  - Static file serving for HTML/CSS/JS
  - Serverless functions for API endpoints
  - Automatic HTTPS and global CDN distribution
  - Environment variable management for API keys

### Third-Party Integrations
- **Google Site Verification**: Site ownership verification (googled7a8c221b5a9c2ad.html)

### Development Dependencies
- **Node.js**: Runtime environment (v14.0.0+)
- **HTTP Module**: Built-in Node.js server for development
- **File System Module**: Static file serving

**Design Rationale**: Minimal dependencies reduce attack surface and maintenance burden. OpenRouter provides flexibility to switch between AI providers without code changes. Vercel handles infrastructure concerns (SSL, CDN, scaling) allowing focus on application features.