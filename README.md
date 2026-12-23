<img width="1360" height="768" alt="image" src="https://github.com/user-attachments/assets/5b1275fc-a429-4565-8445-c710586123bc" />

🌟 RE-search Agent 🔍


What is Re-search agent?

It is an AI research agent which uses multiple AI agents , APIs and libraries to get info and provide it for free.

Tech Stack📚

1. Fast API for the backend
2. Supabase as the storage and login provider
3. Vercel as hosting provider
4. Uvicorn to run server locally
5. HTML/CSS/JS for frontend
6. Python for backend

APIs and Libraries used for search 🤖

1. Arxiv
2. Wikipedia
3. InternetArchive
4. yfinance
5. OpenAI
6. DDGS
7. Tavily
8. Firecrawl
9. Pymed
10. Github

<img width="704" height="433" alt="main py - re-searcher_agent - Visual Studio Code 23_12_2026 12_21_16 PM" src="https://github.com/user-attachments/assets/82c75294-1412-4f9c-adc3-4e053f6d8e12" />

*🌟How does it work?

The user first selects a mode either norm or max.

<img width="636" height="161" alt="Dashboard - Google Chrome 23_12_2026 1_34_59 PM" src="https://github.com/user-attachments/assets/32a20436-ed2a-427d-b56f-f240a7d12c88" />

1. If the user selects norm mode- The user enters their query in the search box. The query is then sent to "gpt-oss-20b" which then selects an engine best for the query search(the engines include- DuckDuckGo, Tavily and Firecrawl). Then the query is also sent to "gpt-oss-120b" which decides which libraries and API to use and what should be query for each API(the libraries and api include arxiv, wikipedia, pubmed, internet-archive, yfinance and github). Then the same AI makes a query for the selected search engine and all the search part is executed. Finally all the data is given to "gemini-3.5-flash-lite" which then makes a final
 presentable answer for the user if this fails then all the data is given to "nemotron-3.5-lightning-30b-a3b" as a fallback and if the AI thinks the data is not enough it will do the deepScrape again for maximum of 2 times.

<img width="647" height="183" alt="Dashboard - Google Chrome 23_12_2026 1_35_18 PM" src="https://github.com/user-attachments/assets/b1bfdd35-a654-4e64-8476-47417b0c75e6" />

2. If the user uses max mode- The user enters their query in the search box. The query is sent to "gpt-oss-120b" which makes query for all three engines(engines include DDGS, Tavily and Firecrawl). Then the search engine are used to get info after which the query is again sent to "gpt-oss-120b" which then selects the APIs related to the query and makes a search query for them, after which all the the API info is extracted and then given to the final AI. The first Ai is "gpt-oss-120b" and if it fails for any reason then it goes to "gemini-3.5-flash-lite" as a fallback and if even that fails then it goes to "nemotron-3.5-lightning-30b-a3b" as a fallback for the fallback and then we have a final answer for the query.

*AI models used

1. gpt-oss-20b(used for choosing the right search engine in norm mode)
2. gpt-oss-120b(used for deciding libraries , APIs and making their query in both norm and max mode. Also used for getting the final answer in the max mode)
3. gemini-3.5-flash-lite(used to get the final answer in the norm mode and as a fallback in the max mode)
4. nemotron-3.5-lightening-30b-a3b(used as a fallback in both norm and max mode)

*AI Disclosure 🤖

The frontend is made by AI. SO, all the HTML, CSS and JS is made by AI. Where as all the backend, Logic, API integration is made by me.

*🌟 How to use Re-search agent?

1. Using the website https://re-searcher-steel.vercel.app/ 🌐- First visit the website and login using either github or google if not you can also use trial login. after that there are 2 modes "norm" and "max". Just put in your query in the search bar and press the search button and after some time your search result will be generated. If the AI search fails due to Server Overloaded or Token limit issues just try again after a few minutes. This is an issue i cannot solve because I am using free API tiers so there are some rate-limits and overloading issues.

2. Running the agent locally 💻- first install all the libraries using the following command in the 'cmd' -> "pip install fastapi uvicorn openai ddgs firecrawl-py tavily-python arxiv wikipedia pymed internetarchive yfinance PyGithub supabase python-dotenv" .

🔑Then make a .env file with the following items : ai_key = "your_groq_key" , tavily_key = "your_tavily_key" , SUPABASE_URL = "your_supabase_project_url" , SUPABASE_ANON_KEY = "your_supabase_publishable_key , supa_admin_key = "your_supabase_secret_key" , gemini_key = "your_google_aiStudio_key" , fire_key = "your_firecrawl_key" , git_key = "your_github_key" and nv_key = "your_nvidia_key".

📑 Then run the following command -> "uvicorn api.main:app --reload" and then run -> "python -m http.server 5500" and when you visit http://localhost:5500 the agent will be runing there

*Problems and Struggles I faced making this🥲

1. The major problem was to find good AI models which have good free limits and do not have issues regularly
2. Also finding all the free APIs and libraries which could go with my project
3. Learning fastapi because this is my first fastapi project
4. Making all the logic and fallback to make this work perfect everytime for everyone
5. Coping up with the free limits. Such as supabase pausing my project after 7 days and many other

*My initial goal🥅

Initially I just wanted to make an agent which will get info using like 2 or 3 API but this turned out even better because as i made the project i got more ideas and i implemented them in the project.

> Note for the Reviewer- I want to thank you for being patient with me and reviewing my project. If you have any issues or suggestions I would like to hear them and try to solve/implement them. Also want to make this clear that the frontend is made using ai but the backend is made by me so you can just not accept all the hours spent coding in HTML, CSS and JS because the code was AI but I hope you to accept all the hours spent in Python casue it was coded by me.(thank you!).
