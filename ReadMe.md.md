# DuelForge
DuelForge allows users to create and manage their own custom Yu-Gi-Oh! decks, offering a platform to track and build powerful combinations. As a user, you can explore a variety of cards, add them to your deck, and refine your collection to create the perfect strategy. The site also features community-driven events, where you can join or host tournaments, compete, and interact with other card enthusiasts. With an intuitive interface, you can easily navigate through your decks, make quick edits, and see updates in real-time. Whether you're a casual player or a competitive duelist, DuelForge offers a dynamic space to grow your card collection and connect with like-minded players.

[Live Demo](https://duelforge.onrender.com/)

## Technologies
This website uses a combination of many languages, frameworks, and packages to create a working backend API and frontend website. Some of these technologies include
### Languages:
* Python (for backend development)
* JavaScript (for frontend development with React)

### Frameworks:
* Flask (for backend API and routing)
* React (for frontend user interface)
* Vite (for React build tool and development server)

### Packages:
* SQLAlchemy (for database ORM and model management)
* Flask-SQLAlchemy (integration of SQLAlchemy with Flask)
* Flask-Login (for user authentication)
* Alembic (for database migrations)
* requests (for making HTTP requests to external APIs)
* Redux (for state management in React)
* React-DnD (for drag-and-drop functionality)
* React Router (for handling client-side routing)
* Axios (for making API requests from React to the Flask backend)
* Flask-WTF (for handling forms and validation in Flask)

## Features 

### Deck Details
<img width="1196" alt="Deck_details" src="https://github.com/user-attachments/assets/7b3cdef8-7107-4974-adc2-5db73c62b183">
The Deck Details page in DuelForge connects seamlessly to every other feature on the website, serving as a comprehensive hub for exploring individual decks. This page showcases:

* Creator Information: Displays details about the user who built the deck, providing insight into its origins.
* Card Display: Features an interactive view of all cards within the deck. A prominent main card image is shown, dynamically updated when any thumbnail card is clicked. This intuitive design allows users to explore deck compositions effortlessly.

This page required significant backend integration, with API calls to multiple endpoints for retrieving deck data, user information, reviews, and card images. Additionally, it employs Redux to manage state and dynamically update the UI in response to user interactions, ensuring a smooth and responsive user experience.
<img width="862" alt="deckdetails_code" src="https://github.com/user-attachments/assets/d1f240ba-2115-4f7b-91ed-c51fc434f2e2">

## Comments

<img width="439" alt="Screenshot 2024-11-26 at 10 56 21 PM" src="https://github.com/user-attachments/assets/2938cddb-d1ea-4f4a-bd49-6ea6147e2d00">

Users can view comments beneath the deck details, where they can share their own thoughts on the deck if logged in. Once a user submits a comment, they have the option to edit or delete their comment at any time, giving them full control over their contributions. This flexibility ensures users can update their opinions or remove them entirely, enhancing the interactivity and personalization of the platform.


<img width="790" alt="Screenshot 2024-11-26 at 11 01 14 PM" src="https://github.com/user-attachments/assets/29ffb1ae-2a89-43c0-8920-ea70629b9fdf">

<img width="402" alt="Screenshot 2024-11-26 at 10 56 40 PM" src="https://github.com/user-attachments/assets/1a0999b9-3a5a-4568-a76b-7177c8177685">

<img width="755" alt="Screenshot 2024-11-26 at 10 56 51 PM" src="https://github.com/user-attachments/assets/d36353ad-b078-4523-b42f-60c5a8562928">

The complexity of the comment creation feature arises from several factors, starting with asynchronous API requests, which require proper handling using async/await to ensure data is fetched or updated before UI changes occur. The success of the operation depends on the network request completing successfully, and any delay or failure can significantly impact the user experience, making graceful error handling essential. In the case of failure, errors are caught and returned to notify the user, ensuring they understand any issues like network or server problems. Once the request succeeds, the action creator dispatches the new comment to the Redux store, ensuring the UI updates immediately without requiring a page reload. This dynamic state update process involves ensuring that the UI reflects the new comment in the correct position, which requires careful management of the flow of data from the API to Redux and then to the component. Ensuring that the UI remains consistent with the application state after asynchronous operations is a key challenge in this feature.
<img width="648" alt="Screenshot 2024-11-26 at 11 07 33 PM" src="https://github.com/user-attachments/assets/4f485f45-c811-48c6-89a8-e849a577acbe">
<img width="645" alt="Screenshot 2024-11-26 at 11 09 32 PM" src="https://github.com/user-attachments/assets/033c3ff8-be0a-4dca-9dc2-1c725853eb64">

## Home Page
The HomePage in DuelForge presents a significant level of complexity both on the frontend and backend due to its dynamic integration of multiple features and data sources. On the frontend, the page must efficiently handle asynchronous data fetching from multiple Redux actions (getDecks and getEvents), ensuring that the UI is updated with featured decks and events only after the data is successfully loaded. The logic for selecting a random subset of decks and events to feature adds another layer of complexity. A function is used to shuffle the entire list of available decks and events, then slice the array to display a select few as the featured content. This random selection ensures that each user experiences different featured items upon each visit, enhancing engagement. Additionally, proper handling of images and content—especially when some data might be missing—requires careful checks and conditional rendering to ensure a smooth user experience. On the backend, the complexity lies in ensuring that data is retrieved efficiently from the database, with the need to handle large datasets, optimize query performance, and ensure proper error handling for any failed API requests. This multi-layered integration of API calls, dynamic rendering, and responsive UI elements, including the random selection process, makes the HomePage a key part of the application that requires careful attention to both frontend and backend performance and stability.

<img width="1404" alt="Screenshot 2024-11-26 at 11 12 08 PM" src="https://github.com/user-attachments/assets/55123339-a530-4c21-8f4e-5bca25c04866">

## Createing a deck
Creating a deck in DuelForge is an engaging and intuitive process. Users can easily drag and drop cards into their deck, with real-time validation ensuring the deck meets the necessary criteria, such as the correct number of cards and appropriate deck name and description. The frontend leverages React and Redux to manage state and handle data seamlessly, while also providing immediate feedback on any errors. The smooth integration of interactive modals and dynamic UI elements makes the deck creation experience both straightforward and enjoyable.
<img width="1148" alt="Screenshot 2024-11-26 at 11 16 00 PM" src="https://github.com/user-attachments/assets/bc1f345f-a628-457a-afaa-53f908ca9cf3">

## Event Details 
Event details in DuelForge go beyond just displaying key information—they seamlessly integrate Google AMP (Accelerated Mobile Pages) to provide users with a smooth, fast-loading experience. This integration ensures that the map, showing the event's location, loads instantly and is highly responsive, especially for mobile users. By leveraging Google AMP, we enhance the user experience, making it effortless for attendees to quickly view the event’s exact location on an interactive map without delays. With this feature, users can easily explore event details, navigate to locations, and stay informed in a seamless, user-friendly interface.

<img width="1105" alt="Screenshot 2024-11-26 at 11 21 03 PM" src="https://github.com/user-attachments/assets/3d1a0db4-4893-4ce0-ac9e-adc2ac57970d">

<img width="819" alt="Screenshot 2024-11-26 at 11 25 30 PM" src="https://github.com/user-attachments/assets/7395fa7a-dd1a-42e2-81bc-bf7e39db63ce">


* Conditional rendering based on authentication: The map and event details are displayed dynamically based on the user’s login status and whether the user is the event owner.
* Date formatting: The formatDate function is used to convert the start and end dates into a human-readable format.
* Dynamic content rendering: The event name, description, location, date range, and price are dynamically pulled from the Redux store and displayed based on the event data.
* Interactive map: The LoadMap component is used to display the event's location interactively using the address property from the event details.

## Challenges faced in development

### Complex State Management
* With multiple interconnected features like decks, cards, comments, and user profiles, managing the Redux store efficiently was a significant challenge. Keeping the state consistent and updated across components required careful planning and debugging.
### Optimizing API Calls
* Ensuring API calls fetched only the necessary data without redundant requests was crucial for performance. Balancing between detailed API responses and minimal payloads required iteration and optimization.
### Dynamic Card Interactions
* Implementing drag-and-drop functionality for deck building and card interactions proved tricky. Managing the state for draggable elements and ensuring seamless user experience across devices added complexity.
### Conditional Rendering
* Displaying features dynamically based on authentication, ownership, or user roles (like editing or deleting decks and comments) required precise conditional logic, which often needed to be integrated across multiple components.
### Frontend-Backend Synchronization
* Changes to the backend (e.g., updating card details or deck comments) needed to be reflected immediately on the frontend. Handling optimistic updates and ensuring the Redux store synced seamlessly with backend responses was a persistent challenge.

### Error Handling
* Building robust error-handling mechanisms for both frontend and backend was crucial. Ensuring users received meaningful feedback for invalid actions or failed API calls required thoughtful implementation.

## Future Features
### Card Auctions with Real-Time Bidding
* Empower users to auction off cards they own through a competitive bidding feature. The auction system will include real-time updates, allowing users to place bids dynamically and watch auctions as they unfold.
### Social Interaction Features
* Enhance the community experience by enabling users to follow one another and stay updated on their activity. Introduce direct messaging functionality to foster connections and collaboration, making the platform more interactive.
### AI-Powered Assistance
* Integrate an AI assistant to elevate the user experience. This assistant can guide users in navigating the site, provide real-time help with features, and even suggest optimal deck builds tailored to user preferences and playstyle.
