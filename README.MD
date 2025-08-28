# Gemini AI API Implementation with Node.js

This project is a submission for the "Implementing Gemini AI" challenge, part of the **[Maju Bareng AI Bersama Hacktiv8](https://www.hacktiv8.com/projects/avpn-asia)** program. It's a simple REST API server built with Node.js and Express that demonstrates some of the powerful multimodal capabilities of the Google Gemini API.

## Features

The API provides endpoints to interact with the Gemini model for various tasks:

1.  **Generate Text**: Generate text content from a given text prompt.
2.  **Generate from Image**: Analyze an image and generate text content based on the image and a text prompt.
3.  **Generate from Document**: Process a document (like a PDF or text file) and generate a summary or answer questions about it.
4.  **Generate from Audio**: Transcribe an audio file.

## Prerequisites

Before you begin, ensure you have the following installed and configured:

-   **Node.js**: Latest LTS version is recommended.
-   **Google Gemini API Key**: You need an API key to use the Gemini API. You can obtain one from [Google AI Studio](https://aistudio.google.com/apikey).

## Installation

Follow these steps to get the project up and running on your local machine.

1.  **Clone the repository:**

    ```bash
    git clone https://github.com/rikiag/Gemini-API.git
    cd Gemini-API
    ```

2.  **Install dependencies:**

    Install the required npm packages.

    ```bash
    npm install
    ```

3.  **Create a `.env` file:**

    In the root directory of the project, create a file named `.env` and add your Google Gemini API key.

    ```env
    GOOGLE_API_KEY=your_gemini_api_key_here
    ```

## Running the Server

You can start the server using one of the following commands:

-   **Start the server:**

    ```bash
    npm start
    ```

-   **Start in watch mode (restarts on file changes):**

    ```bash
    npm run watch
    ```

Once running, the server will be available at `http://localhost:3000`.

## API Endpoints

You can interact with the API using a tool like Postman or `curl`. All endpoints are `POST` requests.

-   `POST /generate-text`: Generates text from a prompt.
    -   Body: `{"prompt": "Your text prompt"}` (JSON)
-   `POST /generate-from-image`: Generates text from an image and a prompt.
    -   Body: `form-data` with a `prompt` (text) and an `image` (file).
-   `POST /generate-from-document`: Generates text from a document and a prompt.
    -   Body: `form-data` with a `prompt` (text, optional) and a `document` (file).
-   `POST /generate-from-audio`: Generates text from an audio file and a prompt.
    -   Body: `form-data` with a `prompt` (text, optional) and an `audio` (file).

## Screenshots

Here are some examples of the API in action.

### 1. Generate Text
![generate-text](/Screenshots/1.generate-text.png)

### 2. Generate from Image
![generate-from-image](/Screenshots/2.generate-from-image.png)

### 3. Generate from Document
![generate-from-document](/Screenshots/3.generate-from-document.png)

### 4. Generate from Audio
![generate-from-audio](/Screenshots/4.generate-from-audio.png)
