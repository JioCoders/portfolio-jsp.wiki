Welcome to the portfolio-jsp wiki!
https://deepwiki.com/JioCoders/portfolio-jsp
{
  "repo_notes": [
    {
      "content": ""
    }
  ],
  "pages": [
    {
      "title": "Overview",
      "purpose": "Introduce the portfolio-jsp application, its purpose as a Spring Boot portfolio management system, and high-level architecture",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Getting Started",
      "purpose": "Guide users through prerequisites, installation, and running the application locally or with Docker",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Running Locally",
      "purpose": "Instructions for running the application using Maven Wrapper with development and production profiles",
      "parent": "Getting Started",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Running with Docker",
      "purpose": "Instructions for building and running the application using Docker and Docker Compose",
      "parent": "Getting Started",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Architecture",
      "purpose": "Explain the overall system architecture, technology stack, and design decisions",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Technology Stack",
      "purpose": "Detail the frameworks, libraries, and tools used (Spring Boot 3.5.4, Java 21, H2, etc.)",
      "parent": "Architecture",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Configuration Management",
      "purpose": "Explain Spring profiles, environment variables, and how configuration works across dev/prod environments",
      "parent": "Architecture",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Project Structure",
      "purpose": "Describe the package organization, key directories, and architectural layers",
      "parent": "Architecture",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Security and Authentication",
      "purpose": "Comprehensive guide to security architecture, authentication flows, and authorization mechanisms",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Security Configuration",
      "purpose": "Detail Spring Security setup, endpoint protection rules, password encoding, and CSRF settings",
      "parent": "Security and Authentication",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Authentication Flow",
      "purpose": "Explain login process, user details service, and how credentials are validated",
      "parent": "Security and Authentication",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Exception Handling",
      "purpose": "Describe global exception handling strategy and standardized error responses",
      "parent": "Security and Authentication",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "REST API",
      "purpose": "Overview of the REST API structure, versioning, and common patterns",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Authentication Endpoints",
      "purpose": "Document /login and /register endpoints, request/response formats, and authentication logic",
      "parent": "REST API",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Admin Endpoints",
      "purpose": "Document admin user management endpoints, authorization requirements, and operations",
      "parent": "REST API",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "General API Endpoints",
      "purpose": "Document public API endpoints for general operations",
      "parent": "REST API",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "User Management System",
      "purpose": "Explain the complete user management subsystem including services, DAOs, and business logic",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "User Service Layer",
      "purpose": "Detail UserService, CustomUserDetailsService, and business logic for user operations",
      "parent": "User Management System",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "User Data Access",
      "purpose": "Explain UserDao, UserRepository, and data persistence patterns",
      "parent": "User Management System",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Data Layer",
      "purpose": "Comprehensive guide to data persistence, entities, DTOs, and database management",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Entities and DTOs",
      "purpose": "Document User entity, UserDTO, and the separation between persistence and transfer models",
      "parent": "Data Layer",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Repositories and Spring Data JPA",
      "purpose": "Explain UserRepository, custom query methods, and Spring Data JPA usage",
      "parent": "Data Layer",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Database Migrations",
      "purpose": "Detail Liquibase setup, changelog structure, and schema versioning strategy",
      "parent": "Data Layer",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Object Mapping with MapStruct",
      "purpose": "Explain MapStruct configuration, UserMapper, and DTO-Entity transformations",
      "parent": "Data Layer",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Web Interface",
      "purpose": "Document the Thymeleaf-based web interface and static resources",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Portfolio Page",
      "purpose": "Detail the index.html portfolio page, its structure, and client-side features",
      "parent": "Web Interface",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Thymeleaf Configuration",
      "purpose": "Explain Thymeleaf setup, template resolution, and view rendering",
      "parent": "Web Interface",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Deployment",
      "purpose": "Guide to deploying the application to various environments",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Docker Containerization",
      "purpose": "Explain Dockerfile multi-stage build, image optimization, and container configuration",
      "parent": "Deployment",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Render.com Deployment",
      "purpose": "Detail deployment to Render.com platform, configuration files, and environment setup",
      "parent": "Deployment",
      "page_notes": [
        {
          "content": ""
        }
      ]
    }
  ]
}