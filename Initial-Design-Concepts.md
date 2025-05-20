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

![](https://github.com/uzumeri/Cosolvent/blob/main/wikiAssets/wikiGraphics/UserVisibilityCases.png)