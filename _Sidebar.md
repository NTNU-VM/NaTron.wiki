\documentclass[a4paper, 12pt]{book}

\pagestyle{plain}

% Preamble
\usepackage[utf8]{inputenc} % Noedvendig for ae, oe og aa
\usepackage{setspace}\onehalfspacing% Setter linjeavstand. \onehalfspacing \doublespacing
\usepackage[margin=1in]{geometry} % Setter magene til "normal" str
\usepackage{natbib}  % Referansepakke (har kommandoene \citep og \citet).
\usepackage{amssymb, amsmath} % For matematiske symboler
\usepackage[titletoc,header,title]{appendix} % For enumeration of appendix
\usepackage{booktabs} % Nicer table formatting
\usepackage[font=onehalfspacing]{caption} % For e.g. captions without colon after "Figure X"
\usepackage{graphicx} % To include graphics in tex document
\usepackage[export]{adjustbox} % To be able to frame images
\usepackage{enumerate} % To allow Roman numbers in lists
\usepackage{pdfpages}
\usepackage[nottoc]{tocbibind} % To include references in table of contents
\usepackage{textcomp}
\usepackage[hidelinks]{hyperref} % ref urls

%\overfullrule=2cm % Will mark any overfull warnings in the document

\bibliographystyle{chicago} % The style for the format of the bibliography
\renewcommand{\bibname}{References} % To change name of referencelist from Bibliography to References

\begin{document}

%Title page
\begin{titlepage}

\vspace*{1cm}

\LARGE
\noindent Peter S. Ranke and Marc Daverdin

\vspace{0.5cm}

\vspace{1.5cm}

\noindent \textbf{Manual: Searching, importing and editing primary data in NaTron}

\vfill

\large
%\noindent Thesis for the degree of Philosophiae Doctor

\vspace{0.8cm}

\noindent [\textit{A preliminary draft - awaiting final version}]

\noindent Trondheim, December 2018

\vspace{0.8cm}

\noindent Norwegian University of Science and Technology\\
University Museum\\
The Department of Natural History


\vspace{2cm}

\noindent \includegraphics[width=0.4\textwidth]{figures/logo_ntnu_eng_svart.png}

\end{titlepage}
\thispagestyle{empty}


\frontmatter
\chapter*{Description}

\noindent The following document describes the functionality for managing datasets in \textbf{Na}tural History database of \textbf{Tron}dheim (NaTron). The complete processes is described, from login, search, managing datasets and uploading documentation and data sources.\\
\\

\bigskip

\noindent Trondheim\\
December 2018 \hfill \emph{Peter S. Ranke and Marc Daverdin}

\newpage


%Contents
\tableofcontents

\vspace{0.4cm}
%\noindent \textbf{Papers I-IV}

\newpage\hbox{}


\mainmatter


\chapter*{Login}
\addcontentsline{toc}{chapter}{Login}

\begin{figure}[h]

\captionsetup{width=145mm}
\centering
\frame{\includegraphics[width=150mm]{figures/login}}

\caption{To login to the datasets site, go to: \url{https://natron.vm.ntnu.no/DataCollection/Login.aspx} \\
Insert your [username] and [password]. If you do not have a username and password, you need to apply for access,
please fill in the following form: \url{https://natron.vm.ntnu.no/DataCollection/CreateAccount.aspx}
}



\label{login}

\end{figure}


\newpage


\chapter*{Search occurrences}
\addcontentsline{toc}{chapter}{Search occurrences}

To the search occurrences within the data collection go to the 'Search'-tab (Figure~\ref{search_data}).

\begin{figure}[h]

\captionsetup{width=145mm}
\centering
\frame{\includegraphics[width=150mm]{figures/search_data}}

\caption{
To search occurrences, go to: \url{https://natron.vm.ntnu.no/DataCollection/Member/Search.aspx} \\
Set search criteria, and search result. You are also able to download data (after you have made a search.)}

\label{search_data}

\end{figure}


\newpage






\chapter*{Find datasets}
\addcontentsline{toc}{chapter}{Find datasets}


\section*{Filter search}
\addcontentsline{toc}{section}{Filter search}

To find registration site for primary data, go to \url{https://natron.vm.ntnu.no/DataCollection/Member/Edit/Datasets.aspx}
The site has search functionality; seach among dataset name, holder and collections.
You are also able to sort this overview. Select preferred dataset to get a full overview.

\begin{figure}[h]

\captionsetup{width=145mm}
\centering
\frame{\includegraphics[width=150mm]{figures/search_datasets}}

\caption{
Search among datasets with primary data. \\
}

\label{search_datasets}

\end{figure}


\begin{figure}[h]

\captionsetup{width=145mm}
\centering
\frame{\includegraphics[width=150mm]{figures/search_datasets2_autocomp}}

\caption{
Type into the search field and press 'Search' (the search will be autocompleted). \\
}

\label{search_datasets2_autocomp}

\end{figure}


\newpage


\section*{Filter my contributions}
\addcontentsline{toc}{section}{Filter my contributions}


To easily access your own contributions, use the tick-box in the search site.

\begin{figure}[h]

\captionsetup{width=145mm}
\centering
\frame{\includegraphics[width=150mm]{figures/my_contrib}}

\caption{
To view your own contributions use the tick-box in the top of the site. \\
}

\label{my_contrib}

\end{figure}


\newpage


\chapter*{Manage datasets}
\addcontentsline{toc}{chapter}{Manage datasets}

Each dataset will have an overview site like in the figure below (Figure~\ref{Budal_overview2}). All datasets should be complemented by a brief text describing the data (meta-data). To add information to a dataset push 'change current dataset' (located within the red box A). Red box B indicates buttons need for manuveouring between datasets.

\begin{figure}[h]

\captionsetup{width=145mm}
\centering
\frame{\includegraphics[width=150mm]{figures/Budal_overview2}}

\caption{
This is an example overview for the Budal bird monitoring data. \\
}

\label{Budal_overview2}

\end{figure}


\newpage



\section*{Edit description}
\addcontentsline{toc}{section}{Edit description}

Each dataset are editable (after pressing 'change current dataset'). General information (meta-data) for the dataset can be filled out in the textboxes indicated with a red box in figure below (Figure~\ref{Budal_overview2_change1_desc}). First, the name of the dataset can be changed. In the 'Description'-box give a general description of the dataset. What was done, where was it done, when was it done, etc. 
\begin{figure}[h]

\captionsetup{width=145mm}
\centering
\frame{\includegraphics[width=150mm]{figures/Budal_overview2_change1_desc}}

\caption{
The screenshot shows an editable overview for the Budal bird monitoring data. \\
}

\label{Budal_overview2_change1_desc}

\end{figure}

\newpage


\section*{Add rights holder data}
\addcontentsline{toc}{section}{Add rights holder data}


Add collegues that might contribute with description, documentation or data sources for this dataset. The overview over right holders for a dataset are indicated with a red box in figure below (Figure~\ref{Budal_overview4_rightsholder}). Also within the red box is the button to 'add rights-holder'. Select rights holder name from the dropdown list. Then select a role (reader, writer or admin) and function (typically researcher or field assistant). Finally, select a given datatype that rights holder will be assigned to.
\begin{figure}[h]

\captionsetup{width=145mm}
\centering
\frame{\includegraphics[width=150mm]{figures/Budal_overview4_rightsholder}}

\caption{
Adding rights holder to a dataset. \\
}

\label{Budal_overview4_rightsholder}

\end{figure}

\newpage


\section*{Add documentation and data sources}
\addcontentsline{toc}{section}{Add documentation and data sources}


There are functionality to upload various types of data. Digitized datafiles, maps and references to analogue files with complement archive references. The location for file and documentation uploads is indicated with a red box in figure below (Figure~\ref{Budal_overview5_uploadfile}). To add a file or documentation, push 'add documentation' located in the upper left corner of the red box. A box will pop up. Fill in your name in the first text field. Then select documentation type from the dropdown list. Document status defines whether documentation exists only as analogue, only digital or both. Write the document name as you will that it should appear on the server. Archive reference is the documentation physical location, typically a room and shelf number. Select the file from your computer (if digital), skip this step if documentation is analogue. Original file name will be automatically filled in.
\begin{figure}[h]

\captionsetup{width=145mm}
\centering
\frame{\includegraphics[width=150mm]{figures/Budal_overview5_uploadfile}}

\caption{
Adding file or documentation to a dataset. \\
}

\label{Budal_overview5_uploadfile}

\end{figure}

\newpage


\chapter*{Further information}
\addcontentsline{toc}{chapter}{Further information}

\noindent Peter S. Ranke: peter.s.ranke@ntnu.no\\
\noindent University Museum, Erling Skakkesgate  B305

\noindent Marc Daverdin: marc.daverdin@ntnu.no\\
\noindent University Museum, Erling Skakkesgate  B225



\newpage




\end{document}