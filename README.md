# Global ServiceHub

## 1. Project Overview

Global ServiceHub is a responsive web-based service booking platform designed to help users explore available services, view service details, and book services through a simple and user-friendly interface.

The project also includes currency conversion, language selection, voice assistant interface, and an administrative dashboard.

## 2. Features

- Responsive and user-friendly homepage.
- Service listings with category filters.
- Service booking form.
- Booking form validation.
- Booking confirmation.
- Admin dashboard with service analytics.
- Currency converter using the Frankfurter API.
- Currency conversion history.
- Language selection interface.
- Voice assistant interface.
- Custom dark wrench cursor that follows mouse movement.
- Mobile-responsive layout.

## 3. Technologies Used

- HTML5 – Website structure.
- CSS3 – Styling and responsive design.
- JavaScript – Interactive functionality.
- Browser Local Storage – Local booking and history storage.
- Frankfurter API – Currency exchange rate information.

## 4. Project Structure

```text
Global-ServiceHub/
│
├── index.html
├── services.html
├── booking.html
├── admin-dashboard.html
│
├── style.css
├── script.js
├── services.js
├── booking.js
├── currency.js
├── admin.js
├── cursor.js
│
├── practice-data.csv
│
├── assets/
│
├── evidence/
│
└── README.md
```

## 5. How to Run the Project

1. Download or open the Global-ServiceHub project folder.
2. Open the folder in Visual Studio Code.
3. Open `index.html` using a web browser or VS Code Live Server.
4. Navigate through the website using the navigation links.
5. Explore services, make bookings, and test the available features.

## 6. Data and Storage

- Service information is based on the provided practice dataset.
- Booking records are stored using browser Local Storage.
- Admin dashboard displays locally stored booking information.
- Currency conversion retrieves exchange-rate information from the Frankfurter API.
- Conversion history is maintained in the browser.

## 7. Limitations

- Booking information is stored locally and is not shared across different devices.
- The admin dashboard does not include authentication.
- Currency rates are reference rates and may not represent real-time transaction rates.
- The project is a frontend demonstration and does not use a production backend.
- Internet access is required for currency conversion API functionality.

## 8. Future Enhancements

- Backend integration.
- User authentication and authorization.
- Database integration.
- Online payment integration.
- Advanced service management.
- Improved multilingual support.

## 9. Conclusion

Global ServiceHub demonstrates a responsive service discovery and booking platform with interactive features such as currency conversion, booking management, language selection, and an administrative dashboard.

The project provides practical experience in frontend web development and JavaScript-based application functionality.