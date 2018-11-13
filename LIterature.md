Athar, A. (2011). Sentiment Analysis of Citations Using Sentence Structure-based Features. In Proceedings of the ACL 2011 Student Session (pp. 81–87). Stroudsburg, PA, USA: Association for Computational Linguistics. Retrieved from 

●	NLP and Machine Learning can be used to automatically classify sentiment in scientific citations, but some features, such as 1-3-grams and dependency structures, offer better performance than other, more complicated features. 

This paper explores a variety of features for use in automatic sentiment classification of citations in scientific articles retrieved from the ACL anthology. Features include the use of 1-3-grams, specific scientific lexicons of polarized words, count of negations within the sentence, contextual features, parts-of-speech tagging, special dependency structures between words, and other, fairly complicated NLP methods. The authors find that the best features, defined as those with better performance than simple 1-3-grams, are the dependency structures structure that capture relations between words too distant to be captured by trigrams (de Marneffe and Manning, 2008). This paper is one of many to explore those features that are most useful for determining sentiment of citation phrases in scientific articles, and is especially useful to our work because it focuses only on the citation sentence, and does not expand to the wider citation context. Also provided are a list of examples of positive and negative sentiment, which help to define what the author believes to be a negative citation. This paper pays particular attention to why the genre of scholarly discourse is different from other genres, and why different features must be used for sentiment detection


***

Athar, A., & Teufel, S. (2012). Context-enhanced Citation Sentiment Detection. In Proceedings of the 2012 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies (pp. 597–601). Stroudsburg, PA, USA: Association for Computational Linguistics. Retrieved from http://dl.acm.org/citation.cfm?id=2382029.2382125

•	Simple paper. Explores ACL citations, and increases context up to 4 sentence before and after citing sentence to assess sentiment classification performance (see Athar 2011 for details on classification). tIgnoring citation context would result in a loss of sentiment, especially criticism, which tends to exist in surrounding sentences. 

***

Lutz Bornmann, & Hans‐Dieter Daniel. (2008). What do citation counts measure? A review of studies on citing behavior. Journal of Documentation, 64(1), 45–80. 

•	Fantastic (but mostly historical) review of the research into citation classification and citation motivation that illuminates the difficulties in developing theories of citation and comprehensive schemes of understanding the reasons why people cite. It is difficult to summarize a summary, but it should definitely be read, and definitely be cited. 

***

Catalini, C., Lacetera, N., & Oettl, A. (2015). The incidence and role of negative citations in science. Proceedings of the National Academy of Sciences, 112(45), 13823–13826. 

●	Machine learning is a useful tool for automatically classifying citations as positive, negative, or neutral

This article is one of the first to conduct a large-scale computational analysis on the role of negative citations in scientific literature. Data of ~15,000 articles were collected from the Journal of Immunology (1998-2007), and a subset of citations were manually coded as being negative or not. Only about 7% of papers received a negative citation. Using NLTK, they then converted each citation sentence of the full data into a feature set and used it to train and evaluate. The authors find that negative citations usually appear in the results and discussion, came from scientists in close disciplinary/social distance to the cited paper’s author, are given to high-quality or influential papers, and that negatively cited papers receive a small decline in long-term citations. This paper is especially relevant for conducting such a large analysis of citation sentiment, and its methodology should likely be replicated. They also find that negative citations are more different within sections than between sections. The classification scheme used is different than that used for citation function by Valenzuela et al (2015), using a naive bayes network and a feature set related only to the grammar parts of each citation’s context. While interesting, I don’t see justification of methods used, and the paper only concerns a single field and time period. 

***

Chubin, D. E., & Moitra, S. D. (1975). Content Analysis of References: Adjunct or Alternative to Citation Counting? Social Studies of Science, 5(4), 423–441.

•	Historical piece — Content analysis has potential for citation counting by examining the purpose of each citation

Primarily a historical paper created in response to the paper published by M. J. Moravcsik, which originally classified citations and determined the incidence of “perfunctory” citations created this in response to the paper. They read through some papers in high-energy physics, and classify citations into groups such as “basic”, “subsidiary” “Additional info”, “Perfunctory”, or “negation” (the last differentiating between “partial negation” and “total negation”). The authors apply this content-analysis methodology to a set of full papers and “letters” in a physics journal.  They also distinguish between theoretical and experimental papers. But while there are interesting differences, the paper is almost entirely conceptual and the sample size is too low to draw any meaningful conclusions, except that there is value in content analysis. 

***

Demarest, B., & Sugimoto, C. R. (2015). Argue, observe, assess: Measuring disciplinary identities and differences through socio-epistemic discourse. Journal of the Association for Information Science and Technology, 66(7), 1374–1387. 

●	People use different terminology in different disciplines, and this terminology reflects the differing epistemological stances of each discipline

This paper is unique for its comparison of the discourse epistemics between multiple disciplines, namely philosophy, psychology, and physics. By discourse epistemics, the authors roughly mean discourse and terminology that characterizes a discipline or an epistemological approach. Using machine learning, they find which terms serve as the best predictors of these three disciplines, and they find that each discipline uses starkly different terminology. For example, in philosophy, scholars argue, claim, and use words like I, thought, think, while in physics they use words like observe, show, and calculate. The authors also find evidence of psychology being socio-epistemologicaly between philosophy and physics. This paper demonstrates two important things: the value of machine learning to this type of problem and the discourse differences between disciplines which can be exploited when creating a classifier based on citations. This text can be referred to when commenting on differences in disciplinary discourse. 

***

Di Marco, C., & Mercer, R. (2004). Hedging in Scientific Articles as a Means of Classifying CItations. In Working Notes (pp. 50–54). Retrieved from http://citeseerx.ist.psu.edu/viewdoc/ download?doi=10.1.1.596.6941&rep=rep1&type=pdf

•	More than anything a summary of the author’s past works—scientiests mask their criticisms and negative statements by hedging, and often putting hedges in surrounding sentences rather than the citing sentences. Authors create lexicon of hedging words (like “suggest” and “indicate”) and offer examples of common hedging strategies in scientific writings. Their past research demonstrates that hedging is used more often in citation contexts than the text as a whole (indicating authors carefully phrasing their citations). 

***

Ding, Y., Liu, X., Guo, C., & Cronin, B. (2013). The distribution of references across texts: Some implications for citation analysis. Journal of Informetrics, 7(3), 583–592. https://doi.org/10.1016/j.joi.2013.03.003

•	Most highly cited works appear in the introduction and literature reviews of papers, and rankings differ when counting citations by the number of in-text citations rather than in the reference list. 

This paper offers little in the way of methodological insight, but rather can be a source of some important concepts. The authors differentiate between two levels of citation analysis: the syntactic level (location of references, structural characteristics), and the semantic level (meaning of citations, ie: classification or motivation). They authors also make the distinction between references which are the items in the reference list and are counted once, and citations which are the in-text uses of these references. There can be many citations per reference. Authors use 866 journal articles published in JASIS form 2000 to 2011. Counting refernces, highly cited works are most oftenly cited in the intro, then lit review, and then methodology. Whereas when counting citations, the most highly cited works tend to appear in the methodology, then literature review, then intro. The authors maintain that the more often a paper is cited is a better indicator of impact than the number of times it is referenced. 

***

Ding, Y., Zhang, G., Chambers, T., Song, M., Wang, X., & Zhai, C. (2014). Content-based citation analysis: The next generation of citation analysis. Journal of the Association for Information Science and Technology, 65(9), 1820–1833.

•	Literature review of content-based citation analysis, has great sections on automatic classification, applications, and other similar areas of research. Points to a changing landscape of the citation as a unit of measurement, and details how new research might change that landscape 

A literature review that examines content-based citation analysis (CCA), with sections on syntactic CCA, semantic CCA, content analysis, computational linguistics, paper section identification, and citation motivation. The review takes a more historical look at these topics, referencing their first appearances in the literature in the 1970s and 80s, and while missing some important new articles, it still manages to paint a clear image of the field. Being a review, there are few “new ideas” in the paper, although it does make a point to declare the citation as a unit of measurement flawed, and that CCA will open a door to a new and better citation evaluation system. For each section of the review, there is a corresponding “applications” section that details how this research might be used. Overall, it is a fantastic review

***

Dong, C., & Schäfer, U. (2011). Ensemble-style Self-training on Citation Classification (pp. 623–631). Presented at the Proceedings of 5th International Joint Conference on Natural Language Processing, Asian Federation of Natural Language Processing.

•	Use a variety of textual, “physical”, and syntactic features to classify citations into one of 4 categories using a new method, demonstrating reasonable effectiveness

The paper is another computer-sciency paper that attempts a new kind of semi-supervised machine-learning algorithm to automatically classify citations, They use many dozens of papers published in the ACL published in 2007 and 2008, and coded citations (references) as “background”, “fundamental idea”, “technical basis”, and “comparison”. They classify using a variety of textual, physical, and syntactic features. Textual features involve cue word lists, which the authors detail in their paper**. Physical features involve the location of a citation, the popularity or the number of citations in that sentence, and the density or the number of different references in the citation sentence and its neighbor sentences. Syntactic features involve the identification of passive or active voice, which the authors provide regular expressions for identifying.  The authors use a novel type of self-training program, which is not really relevant for discussion here, but find good performance in a low number of training instances. NaitveBayes and BayesNet show robustness in 170 instances, while he ensemble-style training is robust in 40 instances. This paper contains a wealth of data for the implementation of features, in particular for cue words and “voice style” pattern identification.  

***

Erikson, M. G., & Erlandson, P. (2014). A taxonomy of motives to cite. Social Studies of Science, 44(4), 625–637.
 
•	Authors create a new citation taxonomy that can be used to better explore the complexities of citation behavior and motivation, specifically looking at the motivations of the author during the process of writing a scientific paper

The authors create a taxonomy for citations based on the motivations of the paper’s author during the process of writing the paper. The categories in this taxonomy are not mutually exclusive, and complexities often manifest in mixings between categories. Each high-level citation category has several sub-categories that provide a more detailed taxonomy. The authors close with the statement that “it is very difficult to draw any certain conclusions about citing authors motives when reading a finished paper”.
    - Argumentation citations contains those citation function normally seen as “traditional;”, where a citation is actively referred to in a line of argumentation in order to support a standpoint. 
    - Social Alignment citations are used when the motive is found in the author’s identity or self-concept. All sub-categories refer to the ways the citing author presents him or herself through the text, as well as providing the security of a well-defined field. 
    - Mercantile Alignment citations are those employed in order to gain credit of various kinds. This involves giving credits to friends, “transactional citations” whereby one expects a citation in return, self-citation, etc. 
    - Data citations are those used in cases where the cited paper is used as data within the paper, such as in a meta-analysis, or when performing text analysis of scientific publications. 

***

Hu, Z., Chen, C., & Liu, Z. (2013). Where are citations located in the body of scientific articles? A study of the distributions of citation locations. Journal of Informetrics, 7(4), 887–896.

•	Analyzes 350 JOI articles. Citations more like to be located in introduction, are evenly distributed within a section, are cited inside “clusters” of citations, and highly-cited publications are more likely to be cited early and firstly in the article

The authors collect the full text of 350 articles from JOI published between 2007 and 2013, and extrat the locations of all in-text references within each article. They also examine the number of sections, and find that the plurality (28.3%) of articles have 5 sections, many have 4 sections (26.3%), and that 19.4% have six sections. Usually the first and last sections have the lowest amount of text. The introduction has the most citations, and while the concluding sections may have many, the average count is still lower than the introduction. Almost all articles contain citations in the intro; many in the second and third sections, but only 2/3 of papers contain citations in the conclusions section. To show each of these, the authors create a novel scatter-plot visualization that can be repeated if we want to do something similar. The authors then go on to explore a single highly cited paper, the famous Hirsch 2005 h-index paper, to see how it is cited. As expected, of the papers that cite it, it appears predominantly in the beginning of the article, and is more likely to be first. 

***

Jha, R., Jbara, A.-A., Qazvinian, V., & Radev, D. R. (2017). NLP-driven citation analysis for scientometrics. Natural Language Engineering, 23(1), 93–130.
 
●	There exist a variety of methods in NLP (sentiment classification, function classification, automatic citation-context identification, etc) that, especially when used together, offer huge benefits to scientometrics and sentiment analysis

This paper demonstrates the applicability of several NLP methods to scientometrics, specifically the automatic classification of citation sentiment, and the automatic identification of the citation context and scope. Jha et al. also find that a pipeline approach to citation analysis, one that correctly identifies and uses the context of the citation, shows better performance than isolated use of sentiment analysis. The authors present thorough explanations of each of their choices, as well as performance statistics of the various classifiers that they use for each step. This papers is valuable not only for demonstrating the utility of so many methods, but also for arguing for their use together to improve performance and applicability. This paper should be cited whenever considering such an approach. 

***

Hou, W.-R., Li, M., & Niu, D.-K. (2011). Counting citations in texts rather than reference lists to improve the accuracy of assessing scientific contribution: citation frequency of individual articles in other papers more fairly measures their scientific contribution than mere presence in reference lists. BioEssays: News and Reviews in Molecular, Cellular and Developmental Biology, 33(10), 724–727. 

•	Working under the assumption that important references are cited more in-text in a paper than non-important papers, the authors analyze some papers and find that counting citations more accurately reflects scientific contribution, and can help “de-allocate” credit from review papers, which can sometimes overshadow the original work being reviewed. 

In this short paper, the authors claim that the number of in-text citations is a more accurate indicator of scientific quality and impact than whole counting at the reference-level. They conduct a short analysis and find that in the fields of “Biochemistry and Molecular Biology” and “Genetics and Heredity”, that closely related citations are cited more in-text than less-related citations. Closely related papers were defined as those having 10 or more references in common with the citing paper. The authors find that counting in-text citations can also reduce some of the advantage that review-journal receive by being cited more often, and also decreased the rankings of review journals (but I am still not entirely sure how… maybe because people cite original papers in-text more than review journals?). The authors advocate this new strategy to calculate impact. This paper can be cited as an example of why counting in-text citation might be an important factor to classifying citation function or importance. 

***

Jochim, C., & Schüze, H. (2012). Towards a Generic and Flexible Citation Classifier Based on a Faceted Classification Scheme. In Techincal papers (pp. 1343–1358). Mumbai. Retrieved from http://www.aclweb.org/anthology/C12-1082

•	Authors use a faceted classification scheme based on Moravcsik and Murugesan (1975) that allows for 4 different classifications per citation. Then they explore how different types of features affect each facet

I really like this paper, so it is a shame that it was so difficult to find. The authors claim that most studies into automatic citation classification reinvent the wheel, coming up with application-specific citation schemes that disallow careful comparison and “building upon” in the field. Here, the authors seek to create a generic faceted classification scheme, and explore the effectiveness of different feature schemes used in all of the then-current papers. They annotate papers from the ACL and make their annotations available for public use. The author’s annotation scheme, along with the best feature sets for each, is as follows,
    - Conceptual vs. Operational:  Operational features include citations to techniques; tools, etc. so a citation to an algorithm, like a POS tagger, or to an MRI scan would be operational. Lexical, followed by word-level and structural features are the best for this facet
    - Evolutionary vs. Juxtapositional: If citing paper builds on cited work, it is an evolutionary citation while it is juxtapositional if it presents an alternative to the cited work. Lexical, word-level, and sentiment features work well for this classification.  Frequency features alone are not useful, but work well when combined with other features. 
    - Organic vs. Perfunctory: Distinguishes those citations that form the underpinning of the citing work from those more cursory citations. Individually, lexical, word-level, and structure feature sets perform well but not necessarily great when combined together. 
    - Confirmatory vs. Negational: Captures the completeness and correctness of the cited work. A negational citation is usually not derogatory, and a confirmatory citation is usually the “default” because the act of citing another work without mention of weakness or fault is in itself confirmatory. Only sentiment and word-level features improve over the baseline. 

Lexical features include some cure words, and 1-, 2-, and 3-grams. Word-level features include parts of speech, verb tense, verb voice, etc. Sentiment features contain lexicons with scientifically positive and negative words. Location features include location of citation in text, paragraph, section, sentence, etc. Frequency features include citation density and popularity. 

***

Larivière, V., Archambault, É., & Gingras, Y. (2008). Long-term variations in the aging of scientific literature: From exponential growth to steady-state science (1900–2004). Journal of the American Society for Information Science and Technology, 59(2),
 
●	Patterns of citation, specifically related to the age of cited articles, changes over time in response to wars, the internet, and the state of science

Larivière et al. explore the age of literature that articles cite between 1900 and 2004, and they find that the age of cited literature increased during both world wars, had a period of revolutions from 1945 to 1975, and has since existed in a sort of steady state, and that e-print archives have caused users to cite more recent literature more often. The methods used to conduct this research are fairly simple—just averages and medians of scientific fields over time; the more important methodology is the combination of the Web of Science and the Science Citation Index to create such a long span of data. This article should be referred to whenever bringing up the notion of changes in citation behavior over time. 

***

Li, X., He, Y., Meyers, A., & Grishman, R. (2013). Towards Fine-grained Citation Function Classification (pp. 402–407). Presented at the International Conference Recent Advances in Natural Language Processing, RANLP, Hissar, Bulgaria. 

●	A new hierarchical annotation scheme of course (sentiment) and fine (function) classifications can be used to automatically and accurately annotate scientific citations. In particular, semantic features work well, but the presented model is not perfect.  

This paper is another that attempts to demonstrate the usefulness of natural language processing to the study of citation sentiment and function; in this instance, the focus is on a hierarchical classification scheme, defining function as a more fine-grained classification of sentiment. The paper is particularly valuable because it provides detailed examples of each of these classifications, but some instances appear to be too rare and result in too few training cases. The authors explore many features, including surface features such as n-grams, signal words, and pronoun features, negation, and whether or not the citation appears in the caption or description of a table or figures. They also explore semantic features such as parts-of-speech tags as well as dependency features. The best results came from the dependency features and  using a Maximum Entropy (MaxEnt) model. 

***

Moravcsik, M. J., & Murugesan, P. (1975). Some Results on the Function and Quality of Citations. Social Studies of Science, 5(1), 86–92.

●	Provides historical context to the problem of citation function analysis, and one of the initial works to identify citation function and bring to light how this may negatively affect scientometric-based evaluation. 

This is a mostly historical piece that introduced the idea of the various functions of citations, and particularly argued that using citation counts as a metric of impact was flawed because it failed to consider that citations are not necessarily indicative of impact. The authors conducted a cursory analysis of 30 randomly selected physics articels, and, using a annotation scheme of four classifications for each citation, they found that ⅓ of citations were “redundant”, meaning that they were cited for the same reason as another paper, and that about ⅖ of citations are considered perfunctory, meaning that these citations were to work not necessary for the point made in the paper. Moravcsik and Murugesan present a simple and non-rigorous analysis, but use it to bring up a good point: citations are not all equal, and current citation-based evlauation systems might benefit those who perform interesting and fashionable, but not revolutionary or inherently useful research. This paper should be cited when referencing the history of citation function analysis. 

***

Pride, D., & Knoth, P. (2017). Incidental or influential? - Challenges in automatically detecting citation importance using publication full texts. arXiv:1707.04207 [Cs]. Retrieved from http://arxiv.org/abs/1707.04207

•	Authors analyze a set of features from other papers, and find, contrary to past findings, that abstract similarity is a good feature, followed by number of direct citations and author overlap.

To start with, I do not like this paper. They try to compare the performance of their algorithm vs multiple papers, namely Valenzuela et al. (2015) and Zhu et al (2015) but these papers have different definintions of citation importance. They find that the more simple features, like author overlap and number of direct citations, are some of the best features, and that abstract similarity, contrary to past studies, is actually a good feature. I am still not certain what the point of this paper is, other than to re-test some features with some different data, but it at least offers some additional evidence that simple features are the most predictive. 

***

Tuarob, S., Mitra, P., & Giles, C. L. (2013). A Classification Scheme for Algorithm Citation Function in Scholarly Works. In Proceedings of the 13th ACM/IEEE-CS Joint Conference on Digital Libraries (pp. 367–368). New York, NY, USA: ACM. https://doi.org/10.1145/2467696.2467754

•	Short paper—poster actually— that details a classification scheme for citation of algorithms, including 12 low-level and 3 high-level categories (favorable, neutral, and critical). Most algorithm citations are “mentions” without much criticism or discussion, while the next most common are “argument” where weaknesses of algorithms are discussed.

***

Teufel, S., Siddharthan, A., & Tidhar, D. (2006). Automatic Classification of Citation Function. In Proceedings of the 2006 Conference on Empirical Methods in Natural Language Processing (pp. 103–110). Stroudsburg, PA, USA: Association for Computational Linguistics.
 
●	Automatic tagging of a citations function using machine learning and methods from NLP is not only possible, but a worthwhile task for future study

This paper presents a new task: automatically classification of a citation’s function. They use a custom taxonomy which loosely describes citation function as explicitly stating weakness, contrasting or comparing with other work, agreement/usage/compatibility with other work, and neutral; These were further broken into 12, more specific, categories. After manually coding citations from a computational linguistic journal, they then created a classifier using these as training data, mostly relying on cue-phrases and meta-discourse. Other features are also used, such as author overlap, location of citation in paper, sentence tense, and sentence voice. Using the IBk algorithm with 10-fold cross-validation, they find high accuracy for the fine-grained categories, higher accuracy for the four top-level classifications, and even higher or a more broad classification of “positive”, “negative”, or “neutral” citations, demonstrating a strong correlation between citation function and citation sentiment. This is one of the earliest computational analyses of citation function, and although it is limited to a single discipline, it demonstrates the utility of machine learning to such problems. 

***

Teufel, S., Siddharthan, A., & Tidhar, D. (2006). An Annotation Scheme for Citation Function. In Proceedings of the 7th SIGdial Workshop on Discourse and Dialogue (pp. 80–87). Stroudsburg, PA, USA: Association for Computational Linguistics. 

•	This paper basically outlines the 12-category annotation schema for use in automatic citation function, as used by Simone Teufel in her more famous 2006 paper. Few interesting findings, except that “weakness”, or “negative” citations are often difficult to annotate due to the use of hedging and “hiding” opinions for political reasons.

***

Valenzuela, M., Ha, V., & Etzioni, O. (2015). Identifying meaningful citations. Presented at the 29th AAAI Conference on Artificial Intelligence, AAAI 2015, AI Access Foundation. 

●	Some citations are important, while others are incidental; important or meaningful citations indicate more important literature, and machine learning offers the potential to automatically classify the importance of citations. This text also identifies indirect citations, making it unique compared to others

This paper, authored by members of the organization Semantic Scholar, creates a successful classifier to determine whether or not a citation in an article is important, or incidental. Important citations are loosely those that the authors use or extend upon, while incidental citations are those that are discussed or related, but do not directly impact the current work. Their machine learning model contained some obvious features, along with features such as pagerank, abstract similarity, and indirect citations; indirect citations are obliterated references, those that are so common that they aren’t cited, such as pagerank. Indirect citations are identified using a fairly lengthy process, but ultimately are one of the weaker features in determining importance of citation, along with pagerank and abstract similarity. The strongest predictors of importance of citation are #direct citations per section (cited more throughout paper), total number of instances in paper, author usefulness, boolean of whether or not it contains “we follow”, “we use”, etc. computer science subfield of research, and whether the citation appears in a table/figure caption. With all features, there is a precision of 62% when recall is at 90%. This is likely the first paper to consider and classify the importance of citations.

***

Wan, X., & Liu, F. (2014). Are all literature citations equally important? Automatic citation strength estimation and its applications. Journal of the Association for Information Science and Technology, 65(9), 1929–1938.
 
•	Calculates “strength values” to asses the importance of each for citations at the paper-level, finds good correlation with human-coded data.

This is a technical paper that uses a somewhat novel approach to classifying citations at the paper-level (which I have been terming references). They create a scheme using values from 1 to 5 to assess citation “strength” or “importance”, where a value of 1 corresponds to a citation that is very trivial or marginally related, to a citation that is very important, highly related, as serves as a “basis” that the current paper is extending. Two people labeled 820 papers from the ACL anthology with good correlation between annotators; the numeric scale, rather than distinct classifications, allows the authors to “average” the scores of the raters. They use something called a epsilon-SVR method. They use a small number of features, 4 of which we already have implemented to some extent, but there are 2 which are new, and which I want to use. “Average length of citing sentences” is just the length of the sentences that the citations appear in, with the idea being that longer sentences = more important. There is also “average density of citation occurrences”, which is simply the shortest word density between citations. All these features were found to be useful. Applying this, the authors find pretty god performance, and that only 14% of citations are “very important”. They then apply the method to measure author and paper influence, and discover that some of the rankings of top papers change, but I don’t think by that much.  

***

Westergaard, D., Stærfeldt, H.-H., Tønsberg, C., Jensen, L. J., & Brunak, S. (2017). Text mining of 15 million full-text scientific articles. bioRxiv, 162099. https://doi.org/10.1101/162099

•	Authors (biologists) mine 15 million scientific articles. Find potential for future use (in the biosciences). 

Here the authors take 15 million full-text English scientific articles from Springer, Elsevier, and PubMed, published between 1823 and 2016. The authors primarily care about showing the potential of full-text mining for the biosciences and drug/gene interactions, but conduct some cursory analysis on the features of the corpus. The number of full-text papers grows exponentially over a long period, and that publications in the “health sciences” made up the vast majority of publications until about 1950, at which point they drastically lost ground and now make up only 25% of the corpus. The number of one-page articles has been rapidly decreasing, but the number of articles with 11+ pages has been increasing. The authors go on to do some benchmark analysis with named-entity recognition, but it doesn’t seem relevant to us. 

***

Zhu, X., Turney, P., Lemire, D., & Vellino, A. (2015). Measuring academic influence: Not all citations are equal. Journal of the Association for Information Science and Technology, 66(2), 408–427.

•	They uses terminology of citation influence, whereby “An influential reference is one that inspired a new idea, method, experiment, or research problem that is a core contribution of the citing paper” and using this definition, explore a wealth of features, the best of which was author overlap and in-text citation count 

This is another very important paper, where the authors explore many types of features for classifying citations as influential. 40 authors of scientific papers filled out an online form of the most important citations in their papers, resulting in a dataset of about 100 papers and ~3,000 references labeled as important or not important; this data was used as the gold-standard dataset.  Most of these papers come from computer science, from the US, UK, and Canada. They then explore a myriad of features, categorized into different types, such as similarity features (abstract similarity, title similarity, etc.), position based features (position in text), context-based features (what position in the sentence does the citation appear? Is the author explicitly mentioned? meaning of words in citation context, etc.), and count-based features (how often does it appear).  Count-based features were some of the most predictive features in the dataset, followed by similarity-based features, especially title-abstract similarity. There are some other smaller findings for each feature. They authors also explore the idea of a influence-primed citation counting system, whereby citations are weighted by the number of times they appear in a paper, and find encouraging evidence that such weighing could identify the “best scholars”. 




