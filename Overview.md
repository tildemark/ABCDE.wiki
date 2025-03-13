# Overview

## All Business Centralized Data ERP System (ABCDE)

**ABCDE** is a full-featured ERP system designed to centralize and streamline business operations. This project is built using:

- **Backend:** CodeIgniter 4 (API)
- **Frontend:** Next.js
- **Database:** MySQL 8
- **Containerization:** Docker

## Project Structure

Currently, the API is being developed under the main project folder. However, as the project progresses, the API will be moved into a dedicated `api/` folder. The frontend will be developed separately and integrated step by step.

```
/abcde
  ├── api/ (Planned location for API)
  ├── frontend/ (Planned Next.js frontend)
  ├── docker/ (Docker configurations)
  ├── database/ (SQL migrations, seeders, backups)
  ├── .env (Environment variables)
  ├── INSTALLATION.md (Setup guide)
  ├── README.md (Project summary)
```

## Development Roadmap

### Phase 1: API Setup (Current Focus)

- Set up CodeIgniter 4 API in a Docker container
- Ensure it runs properly with required dependencies
- Establish authentication (e.g., Firebase JWT)

### Phase 2: API Expansion

- Develop core ERP modules piece by piece (HR, Accounting, Inventory, etc.)
- Implement role-based access control (RBAC)
- Optimize database queries and indexing

### Phase 3: Frontend Development

- Set up Next.js frontend
- Connect it with the API
- Implement responsive UI/UX

### Phase 4: Deployment & Optimization

- Deploy to cloud (AWS, DigitalOcean, etc.)
- Set up CI/CD pipelines
- Performance tuning and security enhancements

---

Next: [[Installation Guide](https://chatgpt.com/c/Installation-Guide)](./Installation-Guide)