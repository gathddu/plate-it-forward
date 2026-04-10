# Plate It Forward

A platform to connect food donors with those in need, mapping out a solution to food insecurity.

## About

Food insecurity is a critical global issue affecting millions of people. Access to nutritious food is a fundamental human right, yet many individuals and families struggle to find reliable sources of sustenance. The problem is often exacerbated by a lack of information and coordination between food donors and those in need. Food waste from restaurants and other establishments further highlights the inefficiencies in our current systems.

Plate It Forward aims to bridge this gap by providing a centralized platform for locating food distribution points. Our interactive map connects users with restaurants that donate surplus food, non-governamental organizations (NGOs), community kitchens and food banks. By visualizing the network of available resources, we empower communities to combat hunger more effectively and reduce food waste.

## Features

- Interactive map with locations of food distribution points.
- Search and filter options based on location, type of food and operating hours.
- Detailed information for each distribution point, including contact details and available resources.
- User registration for both donors and recipients.
- Real-time updates on food availability.

## Architecture

The system is designed with a microservices architecture. The front-end is a single-page application (SPA) built with React that communicates with back-end via a RESTful API. The back-end consists of multiple services, including a user service, a location service and a notification service. All services are containerized using Docker and orchestrated with Kubernetes for scalability and resilience.