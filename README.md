# MastersThesis

## Name
Navigating the Past: Using Annotations and LLMs for Corpus Preparation and Identifying Valid Itineraries in Historical Travelogues

## Description
In historical travelogues, integrating the mapping of place and person entities while accounting for their travel connections enhances the understanding of itinerary structures. Previous methods have predominantly analyzed place and person entities independently, utilizing essential Named Entity Recognition (NER) techniques or associating persons with places through spatial categories within a specified narrative timeframe. However, these approaches struggle to identify valid itineraries, as texts often refer to places that are not part of the journey. To address this limitation, this study introduces a fundamental methodology that categorizes places based on their travel relationships, distinguishing whether they are part of the journey or not. The primary objective of this research is to accurately extract and validate itineraries from English historical travelogues by assigning travel-related categories—such as valid connections between characters, character-specific travel connections, and identification of places integral to the journey—to co-occurring person and place entities within text segments. Additionally, this categorization considers the linguistic context, spatial relationships, and temporal dimensions. This approach aims to systematically reconstruct and interpret travel narratives by developing comprehensive annotation guidelines, ensuring a thorough understanding of historical journeys and their contextual significance. These guidelines will facilitate accurately identifying and categorizing travel-related elements, such as character interactions, travel connections, and journey-specific locations, enabling a structured and reliable analysis of historical travelogues. For evaluation purposes, a corpus of 120 pages drawn from 19th-century English-language travelogues about the Ottoman Empire has been manually annotated following these guidelines, creating a gold-standard dataset to test this approach. Furthermore, this study incorporates domain-specific prompt creation to leverage advanced large language models (LLM) to predict the relationships between extracted entities autonomously. By designing customized prompts that align with the linguistic and contextual nuances of historical travelogues, the study enhances the ability of LLMs to accurately identify and classify person-place interactions, action tags, and other relevant relationships. This approach improves the precision and recall of the models and ensures that the predictions are contextually relevant and aligned with the research objectives. Using domain-specific prompts represents a strategic adaptation of LLMs to the unique challenges of historical text analysis, enabling more effective and reliable automation of complex annotation tasks. It is to be mentioned that LLMs, like most neural network models, are black boxes. While several studies discuss the explainability aspect of LLM models, they are not part of this study. Finally, this study represents a foundational effort to integrate the modeling and analysis of place and person entities within narrative texts, providing historians and researchers with a tool to identify and validate historical travel routes accurately. The results demonstrate the robustness of the annotation framework, as evaluated through precision, recall, and F1 scores, with specific models achieving high levels of accuracy.

## Data Structure (Corpus)
```xml
<BookID>003</BookID>
<Page></Page>
<Author> Richard Chandler </Author>
<Title>
TRAVELS IN ASIA MINOR, AND GREECE: OR. An Account of a Tour MADE AT THE EXPENSE OF THE SOCIETY OF DILETTANTI. By R. CHANDLER, D.D. FELLOW OF MAGDALEN COLLEGE; AND OF THE SOCIETY OF ANTIQUARIES. 
</Title>
<Volume>1</Volume>
<Edition>3rd</Edition>
<Published>1817</Published>
<Publication> FOB JOSEPH BOOKER, </Publication> 
<Other_Travellers> MR. REVETT AND MR. PARS. </Other_Travellers>

<Page>33</Page>
<Chapter_Title>TRAVELS IN ASIA MINOR CHAP. I. </Chapter_Title>
<Chapter_Summary>Voyage to the strait of GibraltarCustom of the sailors—Our passage through the strait. A species of porpoise described. The sun-set remarkable—Ancient accounts of it—The cause. </Chapter_Summary>
<Data>
We embarked at Gravesend on the 9th of June, 1764, in the Anglicana, a ship carrying sixteen guns, and thirty-two men, burden about three hundred tons. The commander was Capt. John Stewart; the price of our passage to Turkey sixty guineas. We had a fair wind ; but our pilot, being in liquor, did not sail that evening. On Whitsunday, early in the morning, we got under way with a brisk gale, and arrived in the Downs about four in the afternoon. The next day we weighed anchor again, and proceeded to Falmouth to complete our cargo. We were detained there from the 17th to the 24th, when we recovered our anchor with some difficulty, and got clear of the harbour. A signal was made for a pilot, but he did not come on board soon enough to be of use. The wind had been very high while we were in the port of Falmouth, and the weather was still unsettled.
</Data> 
```
## Installation 
Programming language: Python  
Required packages:    
# Install necessary libraries in Colab
`!pip install openai -U`
`!pip install python-docx pypandoc`
`!apt-get install pandoc`
`!sudo apt-get install -y pciutils`
`!curl -fsSL https://ollama.com/install.sh | sh # download ollama api`
## Author and acknowledgment 
Tarjia Alam Nisha. Thanks to Dr. Joerg Wettlaufer and Dr. Franziska Pannach for supervising this project.

