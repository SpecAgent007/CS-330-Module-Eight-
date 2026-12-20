# CS-330-Module-Eight-

1. How do I approach designing software?

This project taught me to break complex objects down into simple geometric primitives and think carefully about how materials, textures, and lighting interact. My process started with a reference layout, then building the scene in layers—ground plane first, then the car, then the roadside trees and street sign—while keeping rendering (SceneManager) separate from camera controls (ViewManager). That habit of planning layouts up front and keeping components modular carries directly into designing backend services and larger software systems.

2. How do I approach developing programs?

I focused on keeping the code modular by putting each object into its own reusable helper function (RenderRoad(), RenderCarBody(), RenderTire(), RenderTree(), RenderStreetSign()) so I could place elements cleanly without duplicating code. Iteration was huge throughout the project, whether it was adjusting light positions to kill harsh glare on the asphalt or testing WASD, QE, mouse look, and projection toggles in real time. Across the milestones, my approach shifted from just getting shapes on screen to writing cleaner, well-commented C++ that is actually easy to debug and maintain.

3. How can computer science help me in reaching my goals?

Educationally, this course gave me hands-on practice with 3D coordinate math, matrices, and C++ libraries like GLFW, GLEW, and GLM, which builds a stronger foundation for my remaining upper-level CS classes. Professionally, I'm aiming for cloud infrastructure, networking, or cybersecurity, and the systematic debugging and pipeline troubleshooting I used here translate directly—plus the visualization skills are useful anytime I need to build dashboards or present system data clearly.
