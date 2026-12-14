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
        \textbf{#1} & \small #2 \\
        \small #3 & \small #4 \\
    \end{tabularx}
    \vspace{-2mm}
}

\newcommand{\resumeProject}[4]{
    \vspace{0.3mm}\item
    \begin{tabularx}{\textwidth}{X r}
        \textbf{#1} & \small #3 \\
        \small #2 & \small #4 \\
    \end{tabularx}
    \vspace{-1mm}
}

\newcommand{\resumeSubHeadingListStart}{
    \begin{itemize}[leftmargin=0pt, label={}, topsep=1pt, itemsep=5pt, parsep=0pt]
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

Backend Engineer with a Computer Science degree and hands-on experience building RESTful APIs, real-time WebSockets, relational database workflows, authentication (JWT/RBAC), and AI-integrated services in Python (Django/DRF) and C\# (ASP.NET Core). Focused on clean layered architecture, SOLID principles, and automated testing for production backend teams.

\vspace{-1mm}

%----------SKILLS----------
\section{Technical Skills}

\begin{itemize}[leftmargin=0.05in, label={}]
\item{
    \textbf{Languages:} C\#, Python, SQL, JavaScript, TypeScript
    \\
    \textbf{Backend \& Frameworks:} Django, Django REST Framework (DRF), Django Channels, ASP.NET Core, ASP.NET Core MVC, .NET, Entity Framework Core (EF Core), LINQ, Deno Edge Functions
    \\
    \textbf{Databases \& Cloud:} PostgreSQL, SQL Server, Redis, Supabase, Cloudflare Pages
    \\
    \textbf{Tools \& Engineering:} Docker, Git, GitHub, Nginx, HAProxy, Postman, Swagger/OpenAPI, pytest, RESTful APIs, JSON Web Token (JWT), Role-Based Access Control (RBAC), WebSockets, Background Jobs, OOP, SOLID Principles, Repository/Unit of Work Patterns, Layered Architecture, Gemini API
}
\end{itemize}

\vspace{-1mm}

%----------PROJECT EXPERIENCE----------
\section{Project Experience}

\resumeSubHeadingListStart

%----------CAMPUSHUB API----------
\resumeProject
{CampusHub API}
{University academic, real-time messaging \& AI platform}
{Jul 2026}
{\href{https://github.com/ahmed151515/CampusHup_API}{github.com/ahmed151515/CampusHup\_API}}

\resumeItemListStart

\item \textbf{API \& Auth:} Built a versioned DRF REST API with multi-role RBAC (student, faculty, admin) and JWT refresh-token blacklisting

\item \textbf{Academic Workflows:} Designed PostgreSQL workflows enforcing course prerequisite validation and automatic 4.0 GPA recalculation

\item \textbf{Real-Time Chat:} Implemented live course messaging over WebSockets using Django Channels and Redis pub/sub

\item \textbf{AI Integration:} Integrated the AI academic advisor and essay-grading service into the backend, dynamically injecting live student context (enrolled courses, grades, and academic history) from PostgreSQL into each request

\item \textbf{Tech Stack:} Python, Django, DRF, PostgreSQL, Redis, Django Channels, Supabase, Gemini API, pytest

\resumeItemListEnd

%----------EASY COPY----------
\resumeProject
{Easy Copy}
{Temporary cross-device file and note transfer platform}
{Aug 2026}
{\href{https://easy-copy.pages.dev/}{easy-copy.pages.dev} \quad \href{https://github.com/ahmed151515/easy_copy}{github.com/ahmed151515/easy\_copy}}

\resumeItemListStart

\item \textbf{Session Auth \& Security:} Built account-free, password-protected sessions (15/30/60-min TTL) using bcrypt hashing and JWT validation across Deno Edge Functions

\item \textbf{File \& Note APIs:} Built session-scoped REST APIs on PostgreSQL and Supabase Storage with signed file transfers and 100MB / 3-note quota enforcement

\item \textbf{Automated Cleanup:} Implemented a 30-minute cron job purging up to 50 expired sessions per run along with their stored files, notes, and DB records

\item \textbf{Tech Stack:} PostgreSQL, Deno Edge Functions, Supabase, Vue 3, TypeScript, Cloudflare Pages

\resumeItemListEnd

%----------SOCIAL MEDIA APP----------
\resumeProject
{Social Media App}
{Community platform with posts, threaded discussions, and user interactions}
{Oct 2025}
{\href{https://github.com/ahmed151515/Social_Media_App}{github.com/ahmed151515/Social\_Media\_App}}

\resumeItemListStart

\item \textbf{Layered Architecture:} Built a 4-layer ASP.NET Core 8.0 MVC platform (Core, Data, Services, Web) using Repository and Unit of Work patterns to decouple business logic from data access

\item \textbf{Data Access \& Pagination:} Engineered async SQL Server queries with EF Core and LINQ, adding server-side pagination for posts and threaded comments

\item \textbf{Auth \& Access Control:} Configured ASP.NET Core Identity authentication and session-based authorization across communities, posts, and discussions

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