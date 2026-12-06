
# GeoConfess

### WebGIS-Based Spatio-Temporal Campus Social Network

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=flat-square&logo=vercel)](https://full-stack-web-gis-geoconfess.vercel.app/)
![Status](https://img.shields.io/badge/Status-Academic_Prototype-blue?style=flat-square)

> **Maintenance Notice:** The application is currently
> undergoing a technical review due to changes in
> third-party basemap services. Some features may
> be temporarily unavailable.

## Overview

GeoConfess is a location-based WebGIS application developed
during my Geomatics Engineering studies at Hacettepe University.

The project explores Volunteered Geographic Information (VGI)
through a campus-oriented social networking platform,
integrating geotagged content, interactive mapping,
real-time database updates and spatial visualization.

## Key Features

### Geospatial Functionality

- Interactive mapping using Leaflet.js
- Spatial density visualization using heatmaps
- Browser-based geolocation
- Animated campus markers
- City and campus-based filtering
- Distance calculation using the Haversine formula

### Data Management

- Real-time data updates through Firebase Firestore
- Geotagged user-generated content
- Attribute-based content filtering
- Google and anonymous authentication
- Content ownership and moderation controls

### User Interface

- Dark-mode interface
- Responsive web design
- Interactive campus navigation
- Location-based content discovery

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Mapping | Leaflet.js |
| Density Visualization | Leaflet.heat |
| Database | Firebase Firestore |
| Authentication | Firebase Authentication |
| Deployment | Vercel |
| Spatial Methods | Geolocation, Haversine distance |

## System Architecture

```mermaid
flowchart TD
    A[Web Browser] --> B[Application Logic]
    B --> C[Leaflet Map]
    B --> D[Geolocation API]
    B --> E[Firebase Authentication]
    B <--> F[Cloud Firestore]
    F --> G[Real-Time Data Updates]
    G --> C
    C --> H[Spatial Visualization]
```

The application uses a serverless architecture with
client-side spatial processing and managed cloud services
for authentication and data storage.

## Geographic Coverage

The project includes selected university campuses in:

- Ankara
- Istanbul
- Izmir

## Local Setup

Clone the repository:

```bash
git clone https://github.com/mustafabtw/full-stack-web-gis-geoconfess.git
cd full-stack-web-gis-geoconfess
```

Configure a Firebase project with Firestore and
Authentication enabled.

Update the Firebase configuration in `script.js`.

Serve the application using a local development server,
such as Live Server for VS Code.

Configure appropriate Firestore security rules before
enabling public database access.

## Future Development

- Campus polygon-based geofencing
- Spatial autocorrelation analysis
- Moran's I and Getis-Ord Gi* statistics
- 3D campus visualization
- Improved privacy and moderation controls

## Project Status

Academic proof of concept exploring the integration
of WebGIS, VGI and real-time cloud technologies.

## Author

**Mustafa Baran**

Geomatics Engineer | Hacettepe University

[LinkedIn](https://www.linkedin.com/in/mustafa-baran-85a4a5224)
