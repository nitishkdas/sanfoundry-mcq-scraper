# 🕵️ Sanfoundry MCQ Scraper

## 📌 Overview
This is a simple **scraper to collect MCQs from Sanfoundry websites**.  
You just need to give it the **URL of a subject**, for example:  

👉 [https://www.sanfoundry.com/computer-network-questions-answers/](https://www.sanfoundry.com/computer-network-questions-answers/)  

I built this because I didn’t want to keep browsing the website and pressing **next, next, next** just to read the MCQs.  
Instead, I wanted **all questions in one place**.  

Right now, the scraper saves everything into a **JSON file**.  
Next, I plan to add support for exporting the data into a **well-formatted PDF** for offline reading.  

---

## ✨ Features
- Scrapes **MCQs, options, answers, and explanations** from Sanfoundry.  
- Works section by section, collecting all questions.  
- Saves results in a **JSON file** (PDF export coming soon).  
- Uses **Selenium with stealth mode** to avoid detection.  
- Configurable wait times, selectors, and question limits.  

---


## 🛠️ Tech Used
- **Python**  
- **Selenium** (with Chrome WebDriver)  
- **BeautifulSoup** for parsing  
- **Selenium Stealth** for avoiding detection  

---

