User data is combined with other data to create a well-defined set of usable combinations as shown in the diagram below.

* User supplied data is carefully mined and summarized into a profile that the user can approve and/or adjust.
* That profile is automatically used on its own in public galleries of the users.
* A unit of analysis can be assembled by combining the validated profile with the rest of the user data that generated it.
* A system-level process assembles and curates information about the general application(aka industry) context.
* A unit of analysis can be created by combining the validated profile with the industry context.
* A unit of analysis can be created by combining all of the user's data with the industry context
* It is theoretically possible to combine the full user data with the global context of a large LLM like ChatGPT, but that is explicitly NOT supported in this system. It would result it two outcomes.
1. There would be bigger opportunities for hallucinations
2. It would be expensive.


***
![](https://github.com/uzumeri/Cosolvent/blob/main/wikiAssets/wikiGraphics/UserVisibilityCases.png)

***
Grain Beta Application Site

The grain market site will have four general flows of documents and information. All of these will converge at a level where the application site owner can build the query and information operations that it needs. Those operations will have (subject to system rules) access to the various pre-staged information collections that are the end-point of the four ingestion flows. 

In other systems, Cosolvent might be configured with 1 to n user information flows and 1 to m industry context collections. It would be up to the application site owner to decide how to use engineered prompts to ask the right questions to the right set of top level asset collections.

***

![](https://github.com/uzumeri/Cosolvent/blob/main/wikiAssets/wikiGraphics/OverallSystemFlow.png)

***


My first, crude, flow diagram for Cosolvent is shown below. The key steps are as follows:
* Each user has their own account
* They can upload assets (docs, images, video, data files) from their web browser or their phone.
* The files are collected in a raw inputs folder.
* If the assets are in languages other than English, they are translated using a suitable LLM
* At that point, each user has their own, personal collection of information assets.
* The user should have basic edit rights to the assets in this folder (add, replace, delete)
* In order to create a valid user profile, a RAG system takes the assets and responds to a standard system profile-builder prompt
* That produces a new profile with the status "pending"
* The user can review the draft profile and (accept, edit or reject it).
* If the user accepts the profile, it becomes the user's formal reference profile for use in the gallery and any other use.
* If the user rejects the profile, it is discarded and the existing profile remains as the reference profile
* If the user wants to edit the profile, they can do one or both of two things.
1. They can change the assets in their collection and re-run the profile builder
1. They can add their own English language instructions that are appended to the standard profile-builder prompt

***

![](https://github.com/uzumeri/Cosolvent/blob/main/wikiAssets/wikiGraphics/EndToEndUserDataFlow.png)

