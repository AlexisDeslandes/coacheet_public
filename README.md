<a id="readme-top"></a>

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <img src="./coacheet.jpeg" alt="Coacheet Banner" width="50%">

  <h3 align="center">Coacheet</h3>

  <p align="center">
    A mobile application bringing people together to share the cost of professional sports coaching.
  </p>
</div>

<!-- ABOUT THE PROJECT -->
## About The Project

**Coacheet** is a mobile application developed with the goal of making professional sports coaching more affordable and accessible by allowing people to easily group together. Resuming physical activity is often much easier and significantly more motivating when you do it with friends!

> This repository serves as a presentation of an older, archived project. The source code is kept private, but this README and the accompanying video demonstrate my past experience in architecting and building complex, fully-featured mobile applications from scratch.

### Video Demonstration
Since the app is not available on the stores for direct testing, I have recorded a comprehensive video demonstrating its features, animations, and the overall user flow.\
[▶️ watch video](https://www.youtube.com/watch?v=AmYDS_vxaCc)

### Context & Motivation
I built this project right before and during the COVID-19 lockdowns. My primary objectives were:
1. **Product Goal:** Provide a platform where users can re-assemble, form groups, and split the cost of professional coaching services—making it cheaper for everyone while exercising together.
2. **Technical Goal:** Deepen my expertise in **Flutter** and **Dart**, specifically by experimenting with complex custom animations, robust state management, and building a polished, aesthetic UI.

### Key Features
* **Dual Spaces (User & Coach):** Distinct, tailored interfaces and workflows depending on whether you are an athlete looking to train or a professional coach managing clients.
* **Team Formation:** Users can discover, join, and create teams to exercise together and split the coaching costs.
* **Training Management:** Coaches can propose training schedules, and teams can approve them. Includes presence tracking and session history.
* **Social & Community:** Features a dynamic timeline, user stories, and built-in direct messaging to keep groups motivated and engaged.
* **Progress & Nutrition:** Includes gamification elements like achievements and rankings, alongside nutrition tracking (food logging) for holistic health goals.
* **Subscriptions:** Integrated subscription flows for managing access to premium features or coaching services.

### Built With

* [![Flutter][Flutter.dev]][Flutter-url]
* [![Dart][Dart.dev]][Dart-url]
* [![Firebase][Firebase.com]][Firebase-url]
* **Redux** (for scalable State Management)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- HIGHLIGHTS & COMPLEXITY -->
## What to Look For (Technical Highlights)

While the code isn't directly accessible, here are a few areas of technical complexity and architectural choices that I am particularly proud of implementing in this project:

### 1. Complex Custom Animations & UI
I spent a significant amount of time experimenting with and implementing custom animations without relying heavily on pre-built UI libraries. I wanted the app to feel alive and unique.
* **Custom Painters & Clippers:** I heavily manipulated the canvas to create highly custom shapes, visual effects, and fluid transitions (such as dynamic timelines, custom bottom bars, and arc progress indicators).
* **Animated Components:** Smooth, custom transitions are implemented throughout the app to ensure a premium user experience.

### 2. Robust State Management (Redux)
To handle the complex, asynchronous data flow of a social/coaching app, the application state was managed using a robust **Redux** architecture, which scales exceptionally well for a comprehensive Flutter app.
* **Store & State:** Strongly typed state representation ensuring predictable data flow across the entire application.
* **Reducers & Actions:** Strict separation of business logic and state mutation to handle side effects and asynchronous data fetching (like data streams and user subscriptions).

### 3. Clean Architecture & Organization
The architecture was structured to be maintainable and scalable.
* **Clear Separation of Concerns:** Distinct separation between UI screens, reusable components, navigation layers, and backend communication.
* **Strongly Typed Models:** Domain entities like Coaches, Teams, Timelines, and Trainings were cleanly modeled to ensure type safety.
* **Services Integration:** Custom wrappers for interacting seamlessly with Firebase Storage and local notifications.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->
## Contact

Alexis Deslandes - [LinkedIn](https://www.linkedin.com/in/alexis-deslandes-76007a155/) - deslandes.alexis1@gmail.com

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
[Flutter.dev]: https://img.shields.io/badge/Flutter-%2302569B.svg?style=for-the-badge&logo=Flutter&logoColor=white
[Flutter-url]: https://flutter.dev/
[Dart.dev]: https://img.shields.io/badge/dart-%230175C2.svg?style=for-the-badge&logo=dart&logoColor=white
[Dart-url]: https://dart.dev/
[Firebase.com]: https://img.shields.io/badge/firebase-%23039BE5.svg?style=for-the-badge&logo=firebase
[Firebase-url]: https://firebase.google.com/
