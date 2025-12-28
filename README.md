# MSM Courier

A modern courier management website built to streamline shipping, tracking, and logistics operations.

## Overview

MSM Courier is a comprehensive platform designed for managing courier services, including order management, tracking, and customer communications. The website provides an intuitive interface for both customers and staff to manage shipments efficiently.

## Features

- **Order Management**: Create, track, and manage courier shipments
- **Real-time Tracking**: Monitor package status and location in real-time
- **Customer Portal**: Self-service platform for customers to track their packages
- **Admin Dashboard**: Comprehensive management interface for staff
- **Automated Notifications**: Email and SMS alerts for order updates
- **Reporting & Analytics**: Detailed insights into shipping metrics and performance

## Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:

- Node.js (v14 or higher)
- npm or yarn package manager
- Git
- A modern web browser

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/davecustomer355-eng/msm-courier.git
   cd msm-courier
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```
   or
   ```bash
   yarn install
   ```

3. **Set up environment variables**:
   Create a `.env.local` file in the project root and add the required variables:
   ```
   REACT_APP_API_URL=http://localhost:3001
   REACT_APP_ENVIRONMENT=development
   REACT_APP_VERSION=1.0.0
   ```

4. **Start the development server**:
   ```bash
   npm start
   ```
   or
   ```bash
   yarn start
   ```

   The application will open at `http://localhost:3000`

### Build for Production

To create an optimized production build:

```bash
npm run build
```

or

```bash
yarn build
```

The production-ready files will be in the `build/` directory.

## Custom Domain Configuration

### Setting Up msmcourier.online

This section explains how to configure the custom domain **msmcourier.online** for the MSM Courier website.

#### Prerequisites for Custom Domain

- Access to your domain registrar (where msmcourier.online was registered)
- Hosting provider account where the site is deployed
- DNS management access

#### Steps to Configure the Domain

1. **Verify Domain Ownership**
   - Log into your hosting provider dashboard
   - Locate the custom domain settings
   - Add msmcourier.online as a new domain
   - Complete any verification steps (usually via DNS or file upload)

2. **Update DNS Records**
   - Log into your domain registrar's DNS management panel
   - Update the following records:

   **For standard hosting (A record)**:
   ```
   Type: A
   Name: @
   Value: [Your hosting provider's IP address]
   TTL: 3600
   ```

   **For CDN or advanced hosting (CNAME record)**:
   ```
   Type: CNAME
   Name: www
   Value: [Your hosting provider's domain]
   TTL: 3600
   ```

   **Email configuration (MX records - if applicable)**:
   ```
   Type: MX
   Name: @
   Value: [Your mail server address]
   Priority: 10
   TTL: 3600
   ```

3. **SSL/TLS Certificate Setup**
   - Most hosting providers offer free SSL certificates
   - Enable HTTPS in your hosting dashboard
   - The certificate will automatically cover both msmcourier.online and www.msmcourier.online
   - Wait for certificate provisioning (usually 15-60 minutes)

4. **Configure Environment for Production**
   - Update `.env.production` with production settings:
   ```
   REACT_APP_API_URL=https://api.msmcourier.online
   REACT_APP_ENVIRONMENT=production
   ```

5. **Verify Domain Propagation**
   - Use tools like:
     - [DNS Checker](https://dnschecker.org/)
     - [What's My DNS](https://www.whatsmydns.net/)
   - Enter msmcourier.online and verify DNS propagation globally
   - Wait up to 48 hours for full propagation

6. **Test the Domain**
   - Visit https://msmcourier.online in your browser
   - Verify the SSL certificate is valid
   - Test all major functionality
   - Check mobile responsiveness

#### Subdomain Configuration

If you need subdomains (optional):

```
api.msmcourier.online     → API server
admin.msmcourier.online   → Admin dashboard
track.msmcourier.online   → Tracking page
```

Add CNAME records for each subdomain in your DNS settings.

#### Troubleshooting Domain Issues

| Issue | Solution |
|-------|----------|
| Site not loading | Check DNS propagation status; verify A/CNAME records |
| SSL certificate errors | Ensure certificate is installed; check certificate binding |
| 404 errors on pages | Verify routing configuration; check server logs |
| Slow loading | Check CDN settings; optimize images and assets |

## Project Structure

```
msm-courier/
├── public/              # Static files
├── src/
│   ├── components/      # React components
│   ├── pages/          # Page components
│   ├── services/       # API services
│   ├── styles/         # CSS and styling
│   ├── utils/          # Utility functions
│   └── App.js          # Main application component
├── .env.local          # Local environment variables
├── .env.production     # Production environment variables
├── package.json        # Project dependencies
└── README.md          # This file
```

## Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `REACT_APP_API_URL` | Backend API endpoint | https://api.msmcourier.online |
| `REACT_APP_ENVIRONMENT` | Deployment environment | production/development |
| `REACT_APP_VERSION` | Application version | 1.0.0 |

## Available Scripts

- `npm start` - Start development server
- `npm run build` - Create production build
- `npm test` - Run test suite
- `npm run eject` - Eject from Create React App (irreversible)

## API Integration

The application communicates with a backend API. Ensure the API endpoint is correctly configured in your environment variables:

```javascript
// Example API call
const response = await fetch(`${process.env.REACT_APP_API_URL}/api/shipments`);
```

## Security Considerations

- Never commit sensitive data to the repository
- Use `.env.local` for local development secrets
- Enable HTTPS for all production domains
- Implement proper CORS policies
- Regularly update dependencies for security patches
- Use strong authentication mechanisms

## Performance Optimization

- Code splitting for faster initial load
- Image optimization and lazy loading
- Minification and compression in production
- CDN integration for static assets
- Browser caching configuration

## Support & Documentation

For additional help:

- Check the [Issues](https://github.com/davecustomer355-eng/msm-courier/issues) page
- Review API documentation in the backend repository
- Contact the development team

## License

This project is proprietary software. All rights reserved.

## Contributing

For contributions, please:

1. Create a feature branch from `main`
2. Make your changes
3. Submit a pull request with detailed description
4. Ensure all tests pass before submission

## Changelog

### Version 1.0.0 (2025-12-28)
- Initial release
- Core courier management features
- Real-time tracking system
- Customer portal
- Admin dashboard

---

**Last Updated**: December 28, 2025
