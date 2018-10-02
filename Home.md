# Welcome to the DelayedUnity wiki!

### Workflow in this repository:
1. The language of this github is set to English. 
        This affects information (comments etc.) and all the commits.
2. The naming of the branches for features will be **"feature-[name of feature]"**.
        For example: _feature-chairmodel_ is a branch dedicated for a model of a chair.
3. The naming of the branches for bugs will be **"bug-[name of bug]"**.
        For example: _bug-floor-fault_ is a branch dedicated to fix a bug where you can see through floors.
4. The naming of the release branch will be **"release-branch"**.
5. The amount of members that need to approve a pull request and leave a comment are three.
        This is because we are a group of 7. So if 3 people, beside the person who made the request, approve the request, 
        there is a majority. 
6. The naming of the issues will be **"[name of object]"** and an added label that assigns it to **"Bug"** or **"Enhancement"**.
        For example: _chair_ with label _Enhancement_ is an issue dedicated to creating a chair. 
7. The naming of GameObjects will start with a capital letter and if the name consists of two words, use an **"-"** to devide the words.
        For example: _Left-Door_ is a name that meets the agreements. 


### Branching model
Our most stable version can be found on the release-branch
The master branch acts as a develop branch. When the developing of a feature (or the fixing of bugs) is ready to be merged it's mandatory to create a pull request. After the approval of at least 3 team members the feature/bug branch may be merged into the master branch. When we're sure the version on the master branch is stable it may be pushed towards the release-branch.
