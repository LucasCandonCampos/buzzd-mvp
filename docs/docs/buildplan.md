# MVP Development Plan

## Phase 1: Planning & Design

Start by **defining the MVP scope and timeline**.  Write a brief Product Requirements Document (PRD) listing core features and user flows, and create a simple tech spec (stack choices, data flow).  Sketch very basic wireframes or UI mockups (login screen, main page, etc.) so you agree on the essential screens.  Crucially, **plan your 2-day sprint in advance**: break tasks into daily goals and set up version control from day one (initialize a Git repo).  Focus on *minimal, end-to-end functionality* – as one hackathon guide advises, “choose the most efficient route rather than the most impressive” so that you have a working product over complex half-done features.

- Draft a one-page PRD: key objectives and hypotheses to test.
- List core features (e.g. “user login”, “data entry”), then prioritize them.
- Draw quick screen flows (e.g. hand-drawn wireframes) to visualize UI.
- Write a 2-day timeline with checkpoints and commit code often to Git.

## Phase 2: Setup Development Environment

Next, **set up your coding environment and tools**.  Install Node.js and the Expo CLI, then run a new Expo app starter (e.g. `npx create-expo-app myapp`) to bootstrap the project.  Create a GitHub (or similar) repository and commit the initial scaffold.  Since you’re using the Cursor AI editor, open these files and your docs in Cursor so it has context.  **Use React Native with Expo** as your stack – it’s quick to configure and works on Android/iOS out of the box.  Confirm the app runs: open it in Expo Go on a real device or emulator to see your blank screen.

- Install Expo CLI and initialize the project (`expo init`).
- Choose Expo’s blank template (supports both iOS and Android).
- Open the project in your editor and add initial files (README, `.cursor` rules, etc.).
- Configure Cursor’s context: load your PRD, user flow notes, and any schema stub as Cursor *Notepads* or open files.
- Push the initial project to Git.

## Phase 3: Backend Implementation

Implement the backend **quickly using a managed service** so you don’t have to build servers from scratch. For example, set up Firebase or Supabase: create a free project, define your database schema (users, data tables) and enable authentication.  (Supabase, for instance, provides Postgres with auth and storage; it lets you ship login/signup with just a few lines of code.)  Document your schema or API endpoints in a simple text file or diagram before coding.  Then develop iteratively: use test-driven development with Cursor – write a test for one endpoint (e.g. “user can log in”), have Cursor generate the code, run the test, and let Cursor fix any failures  Concentrate on the **core backend features**: user authentication, saving/retrieving data, and any business logic needed for your MVP.

- Create a Supabase (or Firebase) project and configure a “Users” table.
- Enable Auth (email/password) and define storage or other needed services.
- Write a test (e.g. Jest) for each API or function, then ask Cursor to write that code.
- Implement basic data models and queries (or use Supabase client directly in app).
- Iterate until the backend functions (auth, data CRUD) pass your tests.

## Phase 4: Frontend Prototype

Build a **very simple UI** to exercise your backend functionality. Use React Native components without heavy styling – the goal is to connect flows, not polish design. For example, create screens for login, the main feature (e.g. data entry or display), and a profile or dashboard.  Plug in your backend calls: use the Supabase/Firebase client to perform login, fetch data, etc.  Test each screen in Expo Go as you go.  Below is an example of a minimal profile screen – notice how it simply shows user info and a logout button. Keeping the UI this basic lets you focus on functionality:

*Example of a minimal Expo/React Native screen (user profile with logout). Using Supabase or Firebase auth and storage, you can implement a simple profile page like this in minutes. The key is a functional layout (showing user info and buttons); advanced styling can wait.*

- Create essential screens (e.g. Login, Home/Main, Profile). Use Text, Button, TextInput, etc.
- On login success, navigate to the main screen and fetch any needed data.
- Call your backend APIs or SDK (Supabase auth, database queries) from the UI.
- Keep styling minimal: just enough to distinguish elements (e.g. basic layout, margin).
- Continuously test on an actual device via Expo Go to catch errors early.

## Phase 5: Integration & Testing

At this point your front and back ends should be connected. Rigorously **test the entire flow**: log in, use the app’s main features, then log out. Test on multiple devices/emulators via Expo Go to ensure it behaves consistently. Fix any bugs on the spot.  If time allows, write a few end-to-end tests (e.g. Jest tests that simulate API calls or UI snapshots) to guard critical paths.  This TDD loop will catch errors early.  Commit your stable changes often as you verify features.

- Perform manual testing: try both success and failure cases (wrong password, no data, etc.).
- Use Expo’s debugging console (or React Native debugger) to inspect any errors.
- Ask Cursor for help: if a bug appears, write a failing test and have Cursor diagnose/fix it
- Ensure all commits are pushed and code is clean.

## Phase 6: (Optional) Polish & Wrap-Up

With the core MVP working, you can do any quick polish if time permits. Add a basic color scheme or app icon, refine text labels, and ensure all UI elements are aligned. However, remember the MVP goal: **function over form**. If you run out of time, it’s fine to leave the UI rudimentary and focus on a seamless demo of functionality. Finally, prepare to share your Expo app preview link with your teammate and double-check that everything works end-to-end.

By following this phased plan – **Plan → Setup → Backend → Frontend → Test** – you leverage modern tools (Expo, managed backends, Cursor AI) to build a working MVP in a weekend. Using Cursor to scaffold code and BaaS platforms for auth/data lets you “go from idea to live MVP in a weekend”. The priority is a **stably functioning app** over aesthetics; once the backend and core flows work, you can improve the UI later. Good luck!
