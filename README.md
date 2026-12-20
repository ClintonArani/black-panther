# **BLACK PANTHER – ANGULAR WEB APPLICATION**

## **1. Project Overview**

Black Panther is a modern web application developed using Angular. It provides a platform for presenting company information, services, technologies, team members, blog content, and contact information through a responsive and user-friendly interface.

The application is designed with reusable components, organized page structures, and straightforward navigation.

## **2. Technologies Used**

The project was developed using the following technologies:

- Angular 19 – Frontend application framework.
- TypeScript – Main programming language.
- HTML5 – Web page structure.
- CSS3 – Styling and layout.
- Tailwind CSS 4 – Utility-first CSS framework.
- RxJS – Reactive programming.
- Font Awesome 7 – Icons.
- Node.js – JavaScript runtime environment.
- npm – Package management.

## **3. System Requirements**

Before running the application, ensure that your computer has the following installed:

- Node.js
- npm (Node Package Manager)
- Visual Studio Code or another code editor.
- A modern web browser such as Google Chrome, Microsoft Edge, or Mozilla Firefox.
- Internet connection for downloading dependencies.

## **4. Installation and Setup**

Follow these steps to install and run the application.

Step 1: Extract the project ZIP file into your preferred directory.

Step 2: Open the extracted project folder using Visual Studio Code.

Step 3: Open the integrated terminal.

Step 4: Install the required dependencies by executing:

npm install

Step 5: Start the Angular development server:

npm start

Step 6: Open your browser and navigate to:

[http://localhost:4200](http://localhost:4200?utm_source=chatgpt.com)

The application should now be running.

## **5. Application Modules and Pages**

The application consists of the following main pages:

1\. Home Page (/home)

- Provides the main landing page of the application.
- Introduces visitors to the platform.

2\. About Page (/about)

- Provides information about the company.
- Presents the company's background and objectives.

3\. Services Page (/services)

- Displays the services offered by the company.

4\. Team Page (/team)

- Presents information about team members.

5\. Technologies Page (/technologies)

- Displays the technologies associated with the company.

6\. Blog Page (/blog)

- Provides a section for publishing and displaying articles.

7\. Contact Page (/contact)

- Provides contact information and a way for visitors to reach the company.

8\. Not Found Page

- Displays an appropriate page when a visitor navigates to an unavailable route.

## **6. Project Structure**

The project follows Angular's component-based architecture.

Main directory structure:

panther/\
│\
├── public/\
│   └── Static assets and images\
│\
├── src/\
│   ├── app/\
│   │   ├── components/\
│   │   │   ├── header/\
│   │   │   └── footer/\
│   │   │\
│   │   ├── pages/\
│   │   │   ├── about/\
│   │   │   ├── blog/\
│   │   │   ├── contact/\
│   │   │   ├── home/\
│   │   │   ├── notfound/\
│   │   │   ├── services/\
│   │   │   ├── team/\
│   │   │   └── technology/\
│   │   │\
│   │   ├── app.component.ts\
│   │   ├── app.component.html\
│   │   ├── app.config.ts\
│   │   └── app.routes.ts\
│   │\
│   ├── index.html\
│   ├── main.ts\
│   └── styles.css\
│\
├── angular.json\
├── package.json\
├── package-lock.json\
└── tsconfig.json

## **7. Image Loading Optimization**

The application has been modified to eliminate native browser lazy loading on its HTML images.

Previously, images configured with lazy loading could delay downloading until they approached the visible browser area.

The updated implementation uses eager loading, allowing the browser to request images without waiting for them to enter the viewport.

Benefits include:

- Images can begin loading immediately.
- Reduced waiting when scrolling through pages.
- Improved image availability during page navigation.

NOTE: Eager loading does not necessarily make every image appear instantly. Image size, network speed, and server response time can still affect loading performance.

## **8. Running the Application**

To start the development server:

npm start

To generate a production build:

npm run build

To run the application on a different port:

npx ng serve --port 4300

To execute unit tests:

npm test

## **9. Troubleshooting**

**Problem: Dependencies fail to install.**

Solution: Ensure Node.js and npm are properly installed, then execute:

npm install

**Problem: Port 4200 is already in use.**

Solution: Start the application using another port:

npx ng serve --port 4300

**Problem: Images are still loading slowly.**

Solution: Check image sizes, internet connectivity, and the performance of the server hosting the images. Consider compressing large images.

## **10. Future Improvements**

Possible improvements to the application include:

- Integration with a backend API.
- Database connectivity.
- User authentication and authorization.
- Content management functionality.
- Improved image compression and optimization.
- Search engine optimization (SEO).
- Additional security enhancements.

## **11. Conclusion**

Panther demonstrates the development of a modern web application using Angular and related frontend technologies.

Its modular architecture makes the application easier to maintain, extend, and improve. The project also incorporates image-loading changes intended to improve the availability of images throughout the application.

## **12. Developer Information**

**Project Name:** Panther

**Framework:** Angular 19

**Programming Language:** TypeScript

**Application Type:** Web Application

**Development Environment:** Visual Studio Code

**Development Server:** Angular CLI

For additional information about Angular, visit:
