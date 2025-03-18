# Group Members
1. Arthur Dean
2. Praveen Bhandari
3. Crispino Madamba
4. Jesse Singh

# Purpose
Our app's purpose is to help users find matching outfit's online at an equal or affordable price. When logging in, users will be able to import their photos from Pinterest.
* Image uploading: Upload images via Pinterest, or from computer.
* Object and Label Detection : Uses Google Cloud Vision API to detect clothes like shirts, ties, pants, and shoes.
* Fashion Suggestions: Uses Gemini API to suggest affordable/expensive versions of the outfit inputted.
* Database Integration: Amazon Product Advertising API makes clothing results available to user on login.

# System Diagram
![image](https://github.com/user-attachments/assets/63ea421f-ae2e-403f-92b3-8cf338974026)


# Technology Used
* Express, React, and Node for frontend/backend
* Pinterest API for image uploading
* Gemini API for AI integration
* Google Cloud Databases
* Amazon Product Advertising API

# Interface Mockup
![image](https://github.com/user-attachments/assets/04fa94d7-3a47-4daf-902c-0c4d28b030db)

![image](https://github.com/user-attachments/assets/abeca1fa-e5d2-408b-bb89-34f2087a0a58)
User sign up or logs in on top-right corner

![image](https://github.com/user-attachments/assets/8f694fc3-6e31-4c27-b543-97e0cc76c5d4)
The middle of the page allows the user to upload images for processing.

![image](https://github.com/user-attachments/assets/3d0b0ff6-224c-4d6d-9e6b-a755d55dc4f1)
If the user had previous outfits uploaded, they would appear below.

![image](https://github.com/user-attachments/assets/9ec5766d-a406-4381-adbc-8d699e039372)
After uploading an image, the website will offer versions of the outfit.

