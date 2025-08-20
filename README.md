# 🧠 Azure Text Analytics: Sentiment Analysis Mini Project

This project demonstrates how to use **Azure Cognitive Services – Text Analytics API** to perform **Sentiment Analysis** on real customer reviews using **REST API** via **Postman**.

---

## 📌 Project Objective

Analyze real customer reviews using Azure’s prebuilt **Sentiment Analysis** API to classify each review as:
- Positive
- Negative
- Neutral
- Mixed

This is part of a hands-on learning journey aimed at securing a role in AI solution or AI associate positions.

---

## 🔧 Tools & Technologies

- Azure Cognitive Services (Text Analytics API)
- REST API via Postman
- JSON
- GitHub

---

## 📂 Project Files

| File Name | Description |
|-----------|-------------|
| `reviews.json` | Input file containing 10 real customer reviews (Food Delivery App) |
| `sentiment_response.json` | Response from Azure Text Analytics API containing sentiment scores |
| `README.md` | Project documentation and usage guide |

---

## 🚀 How It Works

1. **Create Azure Resource**  
   - Create a Text Analytics resource in Azure portal.
   - Get your `endpoint` and `API key`.

2. **Prepare Input JSON (`reviews.json`)**  
   - Format 10 real reviews using the required structure for Azure API.

3. **Use Postman to Call API**
   - Method: `POST`
   - URL: `https://<your-resource-name>.cognitiveservices.azure.com/text/analytics/v3.2/sentiment`
   - Headers:
     - `Content-Type: application/json`
     - `Ocp-Apim-Subscription-Key: <your-key>`
   - Body: Raw JSON from `reviews.json`

4. **View the API Response**
   - Response includes sentiment labels and confidence scores for each review and sentence.
   - Saved to `sentiment_response.json`.

---

## 🧠 Key Learning Outcomes

- Hands-on with Azure Cognitive Services
- REST API usage via Postman
- JSON structuring for real-world data
- Confidence score interpretation for sentiment results
- End-to-end mini project demonstration for AI job readiness

---

## ✅ What's Next

You can expand this project by:
- Adding **Key Phrase Extraction** (if available in your region)
- Visualizing sentiment results in Python
- Comparing multiple delivery apps
- Deploying a simple UI for non-technical users

---

## 📬 Contact

If you liked this project or have feedback, feel free to connect!

