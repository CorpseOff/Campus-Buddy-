# Campus Buddy: School Helpdesk Chatbot

An intent-based AI chatbot that answers questions about Aadharshila Sr. Sec. School: admissions, timings, fees, facilities, board results and contacts. When it is unsure, it refers the user to the school office. Built as a CBSE Class 12 Artificial Intelligence (843) project.

> **Note:** This is a student project, not an official school website. School facts come from aadharshilaschool.org (read 27 December 2026). Timetables and attendance records are fictional samples.

## Features

- TF-IDF and Multinomial Naive Bayes intent classifier, using the Python standard library only
- Fallback to the school office for low-confidence questions
- Verification step before showing demo attendance
- Browser demo that needs no installation, plus terminal and Streamlit versions

## Run it

```bash
python evaluate.py                 # accuracy and confusion matrix
python cli.py                      # chat in the terminal
pip install -r requirements.txt
streamlit run app.py               # optional web app
```

Or open `web-demo/index.html` in a browser.

## Project structure

| Path | Contents |
|---|---|
| `config/knowledge_base.json` | School facts and answers |
| `data/` | Training questions and sample attendance |
| `preprocessing.py`, `model.py`, `chatbot.py` | Text cleaning, classifier and answer logic |
| `web-demo/` | Browser version |
| `report/` | Project report, logbook and viva questions |

After editing the JSON or CSV files, regenerate `web-demo/data.js`, which the browser version reads.

## Credits

- Credit to [@ev1lrag3d](https://github.com/ev1lrag3d)
- Project contributors: **Neeti** and **Aditi**

## License

The code is released under the [MIT License](LICENSE). The school name, logo and school information belong to Aadharshila School and are not covered by it.
