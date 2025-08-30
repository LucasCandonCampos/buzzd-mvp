# Buzz’d MVP PRD

The proposed MVP is an iOS-only app (built with Expo and React Native) that helps users log alcoholic drinks by scanning them with the camera and computes their estimated Blood Alcohol Concentration (BAC) in real time.  The core workflow is: the user taps **Start Session**, enters personal profile data (e.g. weight, gender), then uses the camera to **scan each drink**.  The app sends each drink image to an OpenAI vision model which identifies the beverage (type and size).  The app converts that to a *standard drink equivalent* (1 US standard drink ≈ 14 g alcohol) and adds it to the user’s intake.  It then computes BAC using a known formula and displays the current BAC% along with a **“time until sober”** estimate that updates live as time passes and new drinks are added.  All data (user profile, drinks, BAC/time) is saved to Firebase Firestore for real-time syncing and storage.  The MVP uses Firestore and Cloud Functions as the backend (no self-hosted servers), and the Expo Camera component for iOS image capture.  OpenAI’s vision-enabled model (e.g. GPT-4o/Vision) processes the drink photos to return textual descriptions of the drink; this text is parsed to determine the drink’s size and alcohol content.

## Goals and Features

- **Core Functionality:** Enable users to record alcoholic drinks via camera scan and get an estimated BAC.
- **User Profile Input:** When tapping *Start Session*, user enters key parameters (e.g. weight in pounds, biological sex). This information is used in the BAC calculation (Widmark formula uses weight and a gender-based body water constant).
- **Drink Scanning:** After setup, the app shows the camera view (using Expo’s `Camera` component). Each time the user takes a photo of a drink, the backend invokes the OpenAI Vision API to identify the drink type and volume. For example, the AI might return “12 oz beer (5% ABV)” or “1 glass red wine (5 oz, 12% ABV)”. The app then converts this to standard drinks (e.g. 12 oz beer at 5% ≈ 1 standard drink ≈ 14 g alcohol) using known standards.
- **BAC Calculation:** The app maintains a running total of alcohol consumed and elapsed time. It applies the Widmark formula:
    
    ```
    BAC = (totalAlcoholGrams / (bodyWeightGrams × r)) × 100
    
    ```
    
    where *r* = 0.68 (male) or 0.55 (female)  After computing the raw BAC, the app subtracts metabolism (roughly 0.015 BAC% per hour) based on time since each drink.  This yields the current estimated BAC%. The formula uses the standard assumption that one U.S. drink ≈ 14 g ethanol.
    
- **Time-to-Sober:** The app computes **time until sober** = (current BAC) / (0.015 per hour). This value is displayed in the UI and updates continuously as real time advances and as new drinks are added. If the user logs additional drinks, the BAC and time-to-sober are recomputed immediately.
- **Data Storage:** Each drinking session (with profile and drink entries) is stored in Firebase Firestore. Firestore is a flexible, scalable NoSQL database that automatically syncs data across clients with real-time listeners Each drink record (timestamp, drink type, volume, standard-drink count) and each session’s BAC history are saved. Cloud Functions will perform the image-to-text classification (calling OpenAI) and could also compute/update the BAC on the server if desired. Using Firestore/Functions means we do not manage our own servers and can easily implement real-time updates.

## User Flow

1. **Launch and Start Session:** On app launch, the home screen has a *“Start Session”* button. Tapping it navigates to a profile-input form (first screen of a session). The form asks for **Weight** (lbs or kg) and **Biological Sex** (Male/Female), and optionally age or start time (defaults to current time). These values are required for the BAC formula After submitting, the app creates a new *session* in Firestore with these profile fields and initial BAC=0.
2. **Drinking Session Screen:** The main session UI shows the current BAC (initially 0.00%) and time-until-sober (initially 0). It also shows a live clock since session start. A prominent camera viewfinder (using Expo Camera) is displayed. Below it, a **“Capture Drink”** button triggers the camera shutter. The user taps it to photograph a drink (bottle, can, or glass).
3. **Image Processing:** When a photo is taken, the image is sent (via an authenticated Cloud Function) to OpenAI’s vision model API. A system prompt instructs the model to identify the beverage type, container size, and approximate alcohol percentage. For example: “Describe this drink and state volume/ABV.” The AI returns a text description (e.g. *“Beer bottle, 12 oz, 5% ABV”*). The function parses this text to extract the number of standard drinks: e.g. 12 oz of 5% beer is 1 standard drink≈14g. This value (the equivalent grams of ethanol) is appended to the session’s totals.
4. **Updating BAC:** After each drink entry, the app computes the new cumulative BAC. Using the Widmark equation, BAC% = (gramsAlcohol / (weight_g × r))×100 – (metabolism×time_since_start). The app then updates the UI with the new BAC and recalculates time-to-sober = BAC / 0.015. These values are also written to Firestore under the session document, so the data persists.
5. **Real-time Monitoring:** Once a session is active, the app continuously updates the displayed BAC and time-to-sober as the clock runs. The elimination rate (≈0.015% per hour) is applied in real time (for example, subtracting ~0.01 BAC every 40 minutes) even if the user doesn’t add more drinks. If the user captures another drink photo, steps 3–4 repeat, increasing the BAC accordingly. The “time until sober” decreases as BAC falls, giving the user an estimate of when their BAC will reach zero.
6. **Session End:** The session can be ended by the user (e.g. tapping “End Session”), which finalizes the data in Firestore. Future analytics or charts could use this data, but are out of scope for the MVP.

## Functional Requirements

- **Platform & Framework:** iOS app built with Expo and React Native. Use the `expo-camera` module to capture photos. Restrict to iOS for MVP. No native Android support initially.
- **User Profile Input:** A form screen collecting at minimum *weight* and *sex* (gender) at session start. These are stored in Firestore with the session ID.
- **Camera Scanning:** The main app screen shows the camera preview. Pressing a capture button takes a photo. The camera component is configured to use the back camera and necessary permissions are handled (via Expo config).
- **Image Recognition (AI):** On capture, invoke a Firebase Cloud Function (HTTPS Callable) to handle the image. The function sends the image (as base64 or URL) to an OpenAI vision-enabled model (e.g. GPT-4o or GPT-4V) via the OpenAI API. The vision model can **describe objects and text in images**, so we leverage it to identify drink type and amount. The function receives the text description (e.g. “a 5% ABV beer can, 12 oz”) and extracts the key info. No dummy data – actual API calls.
- **Standard Drink Conversion:** Use the recognized drink info to determine the number of standard drinks. By U.S. definition, one standard drink = 14 g ethanol. For example, 12 oz of 5% beer ≈ 0.6 fl oz pure ethanol (≈14 g) = 1 drink; 5 oz of wine (12% ABV) ≈ 0.6 fl oz ethanol = 1 drink. We apply these conversions automatically (the AI can provide volume+ABV, or we map common containers to standard values).
- **BAC Computation:** Implement the Widmark formula as backend or client logic. The formula used is:
    
    `BAC = (totalAlcoholGrams / (bodyWeightGrams × r)) × 100`.
    
    We use `r = 0.68` for males and `r = 0.55` for females.  Then subtract `0.015 * hoursElapsed` (where 0.015% per hour is the average alcohol elimination rate.  This yields the current BAC%. The function or client applies this each time and updates Firestore.
    
- **Database (Firestore):** Use Firebase Cloud Firestore to store session data. One document per session, containing user profile, list of drinks (subcollection or array of objects with timestamp, description, stdDrinks), and computed fields (current BAC, timeStarted). Firestore supports real-time listeners and offline caching so the app UI can subscribe to the session document and update immediately when new drinks are added or calculations change.
- **Real-Time Updates:** The front end uses Firestore listeners (e.g. `onSnapshot`) so that any change in the session doc (new drink added, BAC field updated) immediately refreshes the display. For example, time-to-sober can be recalculated on the client every minute as time advances.
- **UI Layout:** Simple, user-friendly interface. Key screens:
    - *Home Screen:* “Start Session” button.
    - *Profile Screen:* Fields for weight and gender, and a confirm button.
    - *Session Screen:* Shows live BAC%, time to sober (HH:MM), and camera view. Also shows a log/list of drinks scanned so far (with icons or text). Primary action is capture button.
    - *Optional Screen:* Session summary with chart (out of MVP scope).
        
        Use large, readable fonts for BAC% and time, with color cues (e.g. green/yellow/red for BAC level) if desired. Keep it minimal.
        
- **Backend Services:** Deploy Firebase Cloud Functions to handle image analysis. Also possibly one function for initializing a session and one for adding a drink. Functions run securely in Google Cloud, so the OpenAI API key is protected. No dedicated server maintenance is needed because Cloud Functions is serverless.

## Calculations and Metrics

- **Widmark Formula:** Our formula (per Indiana University) is:
    
    > “BAC = (Dose in grams / (body weight in grams × r)) × 100”,
    > 
    > 
    > where *r* = 0.68 for males, 0.55 for females.
    > 
- **Standard Drink:** A U.S. standard drink is 14 g of ethanol. Examples: 12 oz beer (5% ABV) = ~1 drink; 5 oz wine (12%) = 1 drink; 1.5 oz liquor (40%) = 1 drink.
- **Metabolism Rate:** We assume a constant metabolism of ~0.015% BAC per hour for all users. Thus, BAC decreases by about 0.01 every 40 minutes if no more alcohol is consumed. The app subtracts this in computing the current BAC.
- **Time-to-Zero BAC:** Calculated as `(current BAC) / 0.015` hours. This is updated live.

## Technical Architecture

- **Client (Mobile):** Expo React Native app (JavaScript/TypeScript). Uses `expo-camera` for photos. Uses `@react-native-firebase/firestore` to connect to Firestore, and calls `firebase.functions().httpsCallable()` to invoke Cloud Functions. The client contains logic to update the displayed BAC/time in real time (e.g. a timer or useEffect hook) and to render the UI.
- **Backend (Firebase):** Firestore holds session documents. Cloud Functions handle heavy logic:
    - *Image Classification Function:* Accepts image, calls OpenAI Vision API, returns drink description and standard drink count.
    - *BAC Update Function (optional):* Could compute BAC given current session data, but this can also be done on the client using data from Firestore.
        
        No other external APIs needed. We avoid any mock data; all scanned images produce real AI responses.
        
- **Data Flow:**
    1. User captures drink photo.
    2. Client calls Functions.imageClassification(photo).
    3. Function sends image to OpenAI, gets text like “Beer can, 12 oz, 5%.”
    4. Function calculates standardDrink = 1 (14g), then writes a new entry to Firestore (`sessions/{id}/drinks` subcollection) and updates cumulative fields in `sessions/{id}`.
    5. Firestore triggers (or client listener) recalc BAC and time in the UI.

## User Interface Design

- **Simple & Intuitive:** The MVP UI should be clean and minimal. Use standard iOS design conventions via React Native components.
- **Profile Entry:** Labeled numeric input for weight, segmented control for sex, Continue button.
- **Session Screen:**
    - Top: “Current BAC: X.XX%” (large font).
    - Below: “Time until sober: Y hr Z min.”
    - Main: Camera view (taking most of screen).
    - Capture button: floating or at bottom center.
    - Drink log: a small list or icons showing previously scanned drinks (e.g. beer mug icon, wine glass icon, etc).
    - Emphasize legibility and ease of use.
- **Colors/Alerts:** For safety, BAC% could be color-coded (green for <0.05, yellow 0.05–0.08, red above 0.08).
- **Animations:** Optional simple feedback after scan (e.g. flash or checkmark).

## Non-Functional Requirements

- **Performance:** Image capture and upload should feel responsive. Cloud Functions/AI response may take a second or two; show a loading indicator.
- **Reliability:** Use Firestore’s offline support for resilience (users could even see past data if briefly offline). Cloud Functions must retry or gracefully fail on API errors.
- **Security:** Do not store any sensitive user data. Use Firebase’s default security rules (sessions should not be publicly accessible). The OpenAI API key is only on the server side.
- **Scope (MVP):** Only iOS, no sign-in or accounts beyond the session. No mock data – all features are functional. Exclude optional features like social sharing or gamification.

## Development Plan (MVP Focus)

1. **Setup:** Initialize Expo project; configure Firebase and Firestore (with React Native Firebase or Firebase JS SDK).
2. **UI Wireframes:** Implement basic screens (home, profile, camera).
3. **Camera & Firestore:** Get photo capture working, and store a test session in Firestore.
4. **AI Integration:** Build Cloud Function to call OpenAI Vision with a sample image. Test classification.
5. **Backend Logic:** In the function, parse the AI result to determine the drink’s standard units; write drink record to Firestore.
6. **BAC Calculation:** Implement BAC formula on the client or in a function; verify with known examples.
7. **Real-Time Updates:** Hook up Firestore listeners to refresh BAC/time on UI changes.
8. **Refinement:** Polish UI, handle edge cases (e.g. scanning errors), add alerts if BAC >0.08, etc.
9. **Testing:** Ensure formula correctness (e.g. compare against an online BAC calculator). Test vision accuracy on common drink photos.

**References:** We will use known medical/formula references: e.g. Indiana University on Widmark formula, definitions of a standard drink, metabolism rate.  We will follow Expo docs for camera usage and Firebase docs for backend to ensure best practices.  All functionality in the MVP will be live (no dummy placeholders) and designed for robustness and clarity.