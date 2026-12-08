%-------------------------
% Resume in LaTeX (ATS-friendly version)
%-------------------------
\documentclass[a4paper,10pt]{article}

\usepackage{ragged2e}
\usepackage[empty]{fullpage}
\usepackage{tabularx}
\usepackage{titlesec}
\usepackage{geometry}
\usepackage{enumitem}
\usepackage[hidelinks]{hyperref}
\usepackage[T1]{fontenc}

\geometry{
    left=1.2cm,
    top=0.55cm,
    right=1.1cm,
    bottom=0.5cm
}

\setlength{\parskip}{0pt}
\setlength{\parindent}{0pt}
\setlength{\tabcolsep}{0in}

% No rule under section titles - simple, plain heading
\titleformat{\section}{
    \raggedright\large\bfseries
}{}{0em}{}
\titlespacing{\section}{0pt}{7pt}{3pt}

%-------------------------
% Custom commands
%-------------------------

\newcommand{\resumeSubheading}[4]{
    \item
    \begin{tabularx}{\textwidth}{X r}
        \textbf{#1} & \footnotesize #2 \\
        \footnotesize #3 & \footnotesize #4 \\
    \end{tabularx}
    \vspace{-2mm}
}

\newcommand{\resumeProject}[4]{
    \vspace{0.3mm}\item
    \begin{tabularx}{\textwidth}{X r}
        \textbf{#1} & \footnotesize #3 \\
        \footnotesize #2 & \footnotesize #4 \\
    \end{tabularx}
    \vspace{-1mm}
}

\newcommand{\resumeSubHeadingListStart}{
    \begin{itemize}[leftmargin=0pt, label={}, topsep=1pt, itemsep=6pt, parsep=0pt]
}

\newcommand{\resumeSubHeadingListEnd}{
    \end{itemize}\vspace{-2mm}
}

\newcommand{\resumeItemListStart}{
    \begin{itemize}[
        leftmargin=3ex,
        noitemsep,
        itemsep=0mm,
        label=--
    ]
    \small
}

\newcommand{\resumeItemListEnd}{
    \end{itemize}\vspace{0mm}
}

%-------------------------
% Document
%-------------------------

\begin{document}
\raggedright
\fontfamily{cmr}\selectfont

%----------HEADER----------
\begin{flushleft}
{\Large \textbf{Ahmed Arafa}}\\
Backend Engineer\\
Phone: +20 115 335 0972 \quad
Email: \href{mailto:ahmed.arafa.engineer15@gmail.com}{ahmed.arafa.engineer15@gmail.com}\\
LinkedIn: \href{https://www.linkedin.com/in/ahmedarafa1515/}{linkedin.com/in/ahmedarafa1515} \quad
GitHub: \href{https://github.com/ahmed151515}{github.com/ahmed151515} \quad
Portfolio: \href{https://ahmedarafa.pages.dev/}{ahmedarafa.pages.dev}
\end{flushleft}

\vspace{-1mm}

%----------SUMMARY----------
\section{Summary}

\small{
Backend Engineer with a Computer Science degree and hands-on experience building RESTful APIs, real-time WebSockets, relational database workflows, authentication (JWT/RBAC), and AI-integrated services in Python (Django/DRF) and C\# (ASP.NET Core). Focused on clean layered architecture, SOLID principles, and automated testing for production backend teams.
}

\vspace{-1mm}

%----------SKILLS----------
\section{Technical Skills}

\begin{itemize}[leftmargin=0.05in, label={}]
\small{
\item{
    \textbf{Languages:} C\#, Python, SQL, JavaScript, TypeScript
    \\
    \textbf{Backend \& Frameworks:} Django, Django REST Framework (DRF), Django Channels, ASP.NET Core, ASP.NET Core MVC, .NET, Entity Framework Core (EF Core), LINQ, Deno Edge Functions
    \\
    \textbf{Databases \& Cloud:} PostgreSQL, SQL Server, Redis, Supabase (Storage \& pgvector), Cloudflare Pages
    \\
    \textbf{Tools \& Engineering:} Docker, Git, GitHub, Nginx, HAProxy, Postman, Swagger/OpenAPI, pytest, RESTful APIs, JSON Web Token (JWT), Role-Based Access Control (RBAC), WebSockets, Background Jobs, OOP, SOLID Principles, Repository/Unit of Work Patterns, Layered Architecture, LangChain, Gemini API
}
}
\end{itemize}

\vspace{-1mm}

%----------PROJECT EXPERIENCE----------
\section{Project Experience}

\resumeSubHeadingListStart

%----------CAMPUSHUB API----------
\resumeProject
{CampusHub API}
{Graduation Project -- Backend lead \& AI integration for a 7-contributor university platform}
{Jul 2026 -- Dec 2026}
{\href{https://github.com/ahmed151515/CampusHup_API}{github.com/ahmed151515/CampusHup\_API}}

\resumeItemListStart

\item \textbf{RESTful APIs \& Security:} Built versioned Django REST Framework (DRF) APIs (\texttt{v1}) with SimpleJWT custom claims, token blacklisting, and Role-Based Access Control (RBAC) for students, faculty, and admins, documented via Swagger/OpenAPI

\item \textbf{Database Design \& Real-Time:} Designed PostgreSQL relational workflows, prerequisite eligibility checks, 4.0 GPA recalculation signals, and real-time WebSocket course chat using Django Channels, Daphne, and Redis

\item \textbf{AI \& RAG Integration:} Built an academic advisor chatbot and essay auto-grader using Gemini API, LangChain structured outputs, \texttt{pypdf} chunking, local \texttt{all-MiniLM-L6-v2} embeddings, and Supabase \texttt{pgvector}

\item \textbf{Automated Testing:} Wrote and verified 607 passing \texttt{pytest} unit and integration tests covering core API workflows, permissions, and mocked AI pipelines

\item \textbf{Tech Stack:} Python, Django 6, DRF, PostgreSQL, Redis, Django Channels, Supabase (pgvector), Gemini API, pytest

\resumeItemListEnd

%----------EASY COPY----------
\resumeProject
{Easy Copy}
{Temporary cross-device file and note transfer platform}
{Aug 2026}
{\href{https://easy-copy.pages.dev/}{easy-copy.pages.dev} \quad \href{https://github.com/ahmed151515/easy_copy}{github.com/ahmed151515/easy\_copy}}

\resumeItemListStart

\item \textbf{System Design \& Authentication:} Designed and deployed an account-free transfer platform on Cloudflare Pages and Supabase with password-protected sessions (15/30/60-min TTL, 100MB \& 3-note limits), bcrypt hashing, and JWT validation across Deno Edge Functions

\item \textbf{Backend \& Storage:} Built session-scoped file and note RESTful APIs using PostgreSQL and Supabase Storage, supporting signed file transfers, upload progress, and resource limits

\item \textbf{Background Jobs:} Implemented a cron-based background job running every 30 minutes, removing up to 50 expired sessions alongside their stored files, notes, and database records per run

\item \textbf{Tech Stack:} PostgreSQL, Deno Edge Functions, Supabase, Vue 3, TypeScript, Vite, Cloudflare Pages

\resumeItemListEnd

%----------SOCIAL MEDIA APP----------
\resumeProject
{Social Media App}
{Community platform with posts, threaded discussions, and user interactions}
{Oct 2025}
{\href{https://github.com/ahmed151515/Social_Media_App}{github.com/ahmed151515/Social\_Media\_App}}

\resumeItemListStart

\item \textbf{ASP.NET Core MVC \& Architecture:} Built a layered social platform (\texttt{Core}, \texttt{Data}, \texttt{Services}, \texttt{Web}) using ASP.NET Core 8.0 MVC, C\#, EF Core, and Repository/Unit of Work patterns to separate business logic from data access

\item \textbf{Database \& Async:} Implemented SQL Server data access with EF Core and LINQ, using asynchronous programming and server-side pagination for posts and threaded comments

\item \textbf{Authentication \& Authorization:} Implemented ASP.NET Core Identity authentication and session-based access control for communities, posts, and discussions

\item \textbf{Tech Stack:} ASP.NET Core 8.0, C\#, SQL Server, EF Core, LINQ, ASP.NET Core Identity

\resumeItemListEnd

\resumeSubHeadingListEnd

\vspace{-1mm}

%----------CERTIFICATIONS----------
\section{Certifications}

\resumeSubHeadingListStart

\resumeSubheading
{ALX Software Engineering Program}
{2024}
{ALX Africa}
{\href{https://savanna.alxafrica.com/certificates/2syEfHe9Xm}{savanna.alxafrica.com/certificates/2syEfHe9Xm}}

\resumeItemListStart
\item \textbf{Backend \& Infrastructure:} Completed 12-month intensive software engineering curriculum; configured Nginx and HAProxy load balancing and firewall rules across Linux web servers
\resumeItemListEnd

\resumeSubHeadingListEnd

\vspace{-1mm}

%----------EDUCATION----------
\section{Education}

\resumeSubHeadingListStart

\resumeSubheading
{Bachelor's in Computer Science}
{2022 -- 2026}
{CHI}
{CGPA: 3.23}

\resumeSubHeadingListEnd

\end{document}
