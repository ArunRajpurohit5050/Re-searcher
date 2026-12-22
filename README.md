<img width="1360" height="768" alt="image" src="https://github.com/user-attachments/assets/5b1275fc-a429-4565-8445-c710586123bc" />

RE-search 🔍: Search anything 🗺️, anywhere 🛰️:

Overview:
It is an AI agent which can do deep research for free and cheap💸.

How Does It Work?

It uses multiple APIs such as firecrawl, duckduckgo, tavily, wikipedia, arxiv, and others.
It gets as much info as possible and gives a complete synthesised answer with all the info.


AI models available

1. gpt-oss-20b(groq)
2. gpt-oss-120b(groq)
3. gemini-3.5-flash-lite(google gemini)
4. nemotron-3.5-lightning-30b-a3b(nvidia nim)

Libraries and apis used

1. arxiv
2. yfinance
3. github
4. pubmed
5. firecrawl
6. duckduckgo
7. openai(python SDK)
8. supabase
9. wikipedia
10. internet archive
11. tavily

How to use it?📑

Just visit the website 🌐: https://re-searcher-steel.vercel.app/ or use the command "uvicorn api.main:app --reload" and "python -m http.server 3000"

How to use the website?🌐

If you visit the website login using github or google, if not you can use the trial login. When inside there are 2 modes norm(uses only one engine) and max(combines tavily, firecrawl, and relevant specialized APIs), first put your query in the search box and hit search and you will have your answer in some time. It may take a bit more time in max mode(if it fails due to rate limits or server issues please just try once more if it still fails then just use the other mode. This is because I am using free-tier AI APIs and they can be overloaded sometimes - it is an issue, I as a developer cannot solve 😅). The frontend might not be that good because it is made using AI but the backend and all the logic is made by me.

Open localhost:3000 to use the agent locally also make a .env file with all the keys🔑.

.env keys🔑

1. ai_key="groq key"

2. tavily_key = "tavily key"

3. gemini_key = "gemini key"

4. fire_key = "firecrawl key"

5. git_key = "github key"

6. SUPABASE_URL = "supabase url"

7. SUPABASE_ANON_KEY = "supabase anon key"

8. supa_admin_key = "supabase service role key"

9. nv_key = "nvidia key"

Note📜- use this command to install libraries "pip install fastapi uvicorn openai ddgs firecrawl-py tavily-python arxiv wikipedia pymed internetarchive yfinance PyGithub supabase python-dotenv"

> For the reviewer:- Being fully transparent, the frontend is made by AI but the backend is fully me- I made all the logic, the `max` and `norm` system and all the API integrations. Also, thank you for being patient and reviewing my project. If you have any feedback, I would be more than happy to hear it.
