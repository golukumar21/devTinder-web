# DevTinder

- Create a Vite + React Application
- Remove unecessary code and create a Hello World App
- Install Tailwind
- Install Daisy UI
- Add Nav Bar component to App.tsx
- Create a NavBar.tsx separate component file
- Installed react router dom
- Create BrowserRouter > Routes > Route=/ Body > RouteChildren
- Create an Outlet in your Body Component
- Create a Footer
- Create a Login Page
- Install axios
- CORS - Install cors in backend => add middleware with configuratiom: origin, credentials: true
- Whenever you are making API call so pass axios => { withCredentials: true }
- Install react-redux + @redux/toolkit: https://redux.js.org/tutorials/quick-start => configureStore => Provider => createSlice => add reducer to store
- Add redux devtools in chrome
- Login and see if your data is coming properly in the store
- NavBar should update as soon as user logs in
- Refactor our code to add constants file + create a component folder
- You should not be able to access other routes without login
- If token is not present, redirect user to login page
- Logout
- Profile page

Body
NavBar
Router =/ => Feed
Router =/login => Login
Router =/connections => Connections
Router =/profile => Profile
