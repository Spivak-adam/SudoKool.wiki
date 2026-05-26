_Owner: Adam Spivak | Created on: 5-21-2026_
**Welcome to the SudoKool wiki!**

This wiki documents the development progress of the SudoKool project, including research, planning, implementation notes, architecture decisions, and technical references used throughout development.

Any information, articles, documentation, tutorials, or resources researched and applied to the project will be included here as citations and references to support the design and development process.

The goal of this wiki is to provide clear documentation of the project’s evolution, showcase development progress, and maintain transparency for the technologies, concepts, and methodologies used while building SudoKool.

## **Overview**

### **Tech Stack**
**Frontend**
 * Angular CLI       : 21.2.12
 * Angular           : 21.2.14
 * Node.js           : 22.14.0
 * Package Manager   : npm 11.15.0
 * Operating System  : win32 arm64

**Backend**
 * C# / ASP.NET Core .NET 10.0.300

**Database**
 * Microsoft SQL Server (Express)

### **Request Flow**
1. User interacts with Angular frontend
2. Angular sends API request
3. ASP.NET Core controller receives request
4. Service handles logic
5. Entity Framework communicates with SQL Server
6. Data is returned to the frontend

### **Research & Citation**
+ [Documentation used](Documentation-used)

### **Challenges & Solutions**

- **Problems encountered:** The problems I've encountered were learning a completely new tech stack in a timely manner. Angular is a more modular front-end programming library, and ASP .NET Core requires a more structured backend. A challenge of mine was learning the structure of these new programming libraries, especially learning to do EF (database migration). I'm used to writing SQL queries and creating the endpoints on the backend in a single TypeScript file. However, in .NET I have to create services, controllers, and models, which then interpret those functions into SQL queries. It was challenging to understand how to write these new kinds of queries.
+ **How you solved them:** I solved this through using thorough research of documentation of each library, as well as watching how to videos on platforms like Youtube. Once I got the tech stack setup, which took the longest, I was able to get the hang of connecting the Angular front end to the .NET backend. Slowly I was able to add functionality to the game