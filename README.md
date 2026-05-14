# 🚀 API Performance Testing with Apache JMeter

This project demonstrates performance testing of the [Restful Booker API](https://restful-booker.herokuapp.com/) using **Apache JMeter**. The goal was to evaluate the API's performance under load by analyzing key metrics such as throughput, response times, error rates, and APDEX scores. The results are visualized through an auto-generated **JMeter HTML dashboard**.

---

## 🔧 Test Summary

- **Tool Used:** Apache JMeter (v5.5+)
- **API Tested:** Restful Booker – a mock hotel booking REST API
- **Test Type:** Load / Performance Testing
- **Users:** 10 concurrent threads
- **Duration:** ~1 minute
- **Ramp-up Time:** 10 seconds
- **Start Time:** 07/27/25, 10:34 PM
- **End Time:** 07/27/25, 10:35 PM

---

## 📌 Endpoints Covered

- `POST /auth` – Authenticate & retrieve token  
- `GET /booking` – Get all bookings  
- `POST /booking` – Create a new booking  
- `GET /booking/{id}` – Retrieve a specific booking  
- `PUT /booking/{id}` – Update a booking  
- `PATCH /booking/{id}` – Partially update a booking  
- `DELETE /booking/{id}` – Delete a booking  

---

## 📁 Project Structure

.
├── Restful-booker.jmx # JMeter test plan
├── index.html # Entry point for the HTML dashboard
├── dashboard/ # Full JMeter HTML report folder
└── README.md # Project documentation

---

## 🧪 Execution Steps

1. **Install JMeter & Java**  
   - Download [JMeter](https://jmeter.apache.org/download_jmeter.cgi)  
   - Ensure Java 8+ is installed and added to system path

2. **Prepare CSV Data File**  
   Create `users.csv` with this format:
username,password
user1,password1
user2,password2

Place it somewhere accessible (e.g., `/home/yourname/Documents/users.csv`)

3. **Run the Test**
- GUI mode: Open `jmeter.sh` / `jmeter.bat`, load `.jmx` file, and hit start  
- Non-GUI mode (recommended):
  ```bash
  jmeter -n -t Restful-booker.jmx -l Restful_Booker.jtl -e -o dashboard
  ```
- This will create a full HTML report in the `dashboard/` folder

---

## 📊 Metrics Available in Dashboard

- ✅ Throughput (requests/sec)  
- ✅ Average Response Time  
- ✅ Error Rate  
- ✅ APDEX Score  
- ✅ Hits per Second  
- ✅ Response Time over Time  
- ✅ Success vs Failure  

> 📂 View full dashboard by opening `dashboard/index.html` in your browser.

---

## 🧠 Notes

- Tokens are dynamically extracted using JSON Extractor and reused for authorized requests
- Each endpoint has assertions to validate response codes
- Designed for scalability and customization
- Suitable for showcasing API reliability and behavior under concurrent load

---

## 📎 Resources

- [Apache JMeter Docs](https://jmeter.apache.org/usermanual/)
- [Restful Booker API](https://restful-booker.herokuapp.com/)

