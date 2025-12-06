# k6 Performance Testing Script - Daraz API

This project demonstrates **load and performance testing** using **k6** with **JavaScript**. The script is designed to simulate multiple virtual users accessing the Daraz Bangladesh website and generate a performance summary.

## Features

- **Virtual Users (VUs):** 5 users run concurrently.
- **Test Duration:** 10 seconds.
- **HTTP Requests:** Sends GET requests to `https://www.daraz.com.bd`.
- **Validation:** Checks that the response status is `200`.
- **User Gap Simulation:** Adds a 1-second pause between requests for realistic load simulation.
- **Summary Report:** Test results are exported as JSON to `C:/k6/summary.json`.
