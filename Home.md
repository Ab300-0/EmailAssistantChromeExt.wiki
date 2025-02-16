
# Email Assistant Chrome Extension Documentation

## **Project Overview:**
The Email Assistant Chrome Extension is a React + Spring Boot-based AI-powered tool designed to help users generate email replies seamlessly within Gmail.

---

## **Project Structure:**

### **Backend (Spring Boot):**
- **`EmailGeneratorController.java`**: Handles API requests for generating email replies.
- **`EmailGeneratorService.java`**: Contains the logic for generating the reply.
- **`EmailRequest.java`**: Defines the data structure for incoming API requests.

### **Frontend (React):**
- **`App.jsx`**: Main React component for handling user inputs, API calls, and displaying the generated reply.
- **`index.jsx`**: Entry point rendering the React application.

### **Chrome Extension Files:**
- **`manifest.json`**: Chrome extension configuration file.
- **`content.js`**: Content script injecting the AI Reply button into Gmail.
- **`content.css`**: Styles for the injected button and related elements.

---

## **Setup and Installation:**

### **Backend Setup:**
1. Clone the repository.
2. Navigate to the backend folder.
3. Run `mvn clean install`.
4. Start the Spring Boot application using `mvn spring-boot:run`.

### **Frontend Setup:**
1. Navigate to the React project folder.
2. Install dependencies using `npm install`.
3. Run the project with `npm run dev`.

### **Chrome Extension Setup:**
1. Navigate to `chrome://extensions` in your browser.
2. Enable **Developer mode**.
3. Click **Load unpacked**.
4. Select the folder containing `manifest.json`.

---

## **Usage Guide:**

1. Open Gmail and compose an email.
2. Click the **AI Reply** button added by the extension.
3. The extension will call the backend API to generate a reply based on the email content.
4. The reply will be automatically inserted into the compose box.

---

## **Common Issues and Debugging:**

- **Backend not responding?** Check if the Spring Boot server is running.
- **CORS issues?** Ensure `@CrossOrigin(origins = "*")` is set in the controller.
- **Content mismatch bug?** Make sure JSON fields sent from React match the backend `EmailRequest` class fields.

---

## **API Reference:**
- **POST `/api/email/generate`**
  - Request Body:
    ```json
    {
      "content": "email body text",
      "tone": "professional | casual | friendly"
    }
    ```
  - Response:
    ```json
    "Generated AI reply as string"
    ```

---

## **Future Enhancements:**
- Add authentication for secure API calls.
- Deploy backend to cloud for public access.
- Enhance the AI model for better email responses.

---



