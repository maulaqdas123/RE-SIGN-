# SIBI Sign Language Web App
# Selamat datang Re-Sign

This web application uses your webcam to detect sign language and translate it into text in real-time. It is built using modern web technologies to ensure performance, reliability, and a great user experience.


- **Next**: Chosen for its SEO and SSR technology that fully support wasm for model functionality.
- **TypeScript**: Ensures type safety and reduces bugs during development.
- **Tailwind CSS**: Offers a highly customizable and utility-first approach to styling, making it easier to maintain and scale.
- **ShadCN**: Provides a consistent and polished set of UI components.
- **React Camera**: Simplifies the integration of webcam functionality into the React application.

## How to setup locally

1. Clone the repo
2. Install the dependencies

```bash
npm install
```

3. Build the project

```bash
npm run build
```

4. Run the project

```bash
npm run dev
```

5. Open the browser and go to `http://localhost:5173/"

## How to use

1. Allow the browser to access the webcam
2. Show your hand sign to the webcam
3. The app will detect the sign and translate it to choosen alphabet

## Deployment

Deployment on Vercel is done automatically when a PR is merged to the main branch.
You can access the deployed app [https://sign-language-myres.vercel.app/](https://sign-language-myres.vercel.app/)
