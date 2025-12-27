# API Collections

This repository hosts a centralized library of API collections and environments to facilitate development, testing, and debugging across various services.

## Overview

These collections are structured to help you quickly interact with project APIs. While currently maintained using **Bruno**, the request structures (headers, bodies, params) are applicable to any API client.

## Repository Structure

The collections are organized by service/project:

*   **actuator/** - Spring Boot Actuator endpoints.
*   **DigitalRegistration/** - Registration and submission workflows.
*   **heroes/** - Heroes API matchups and search.
*   **mdb/** - Main database service interactions (Movies, Bookmarks, Profiles).
*   **mdb-express/** - Express.js backend for MDB.
*   **media-gateway/** - Gateway service endpoints.
*   **openSubtitles/** - Subtitle search integration.
*   **pulag/** - Appointment and scheduling system.
*   **steam/** - Steam platform integrations.
*   **tmdb/** - The Movie Database (TMDB) API integration.
*   **ValucareHealth/** - Health service tokens and SSO.
*   **xbin/** - Internal team requests (Shift management, Overtime).

## Usage

### Using with Bruno (Recommended)

1.  Download and install [Bruno](https://www.usebruno.com/).
2.  Open Bruno and select **Open Collection**.
3.  Navigate to the specific folder (e.g., `mdb`, `tmdb`) you wish to load.
4.  Select the appropriate **Environment** (e.g., `local`, `dev`) from the top right dropdown if available.

### Environment Variables

Check the `environments/` folder within each collection for required variables. Ensure you have the necessary secrets or local configuration set up before running authenticated requests.
