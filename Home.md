# Welcome to the UFS Medium-Range Weather Application wiki!

_If you are looking for the first UFS application release (the Medium-Range Weather Application 1.0) you are in the right place! See the [All Releases](https://github.com/ufs-community/ufs-mrweather-app/wiki/All-Releases%3A-Release-Notes-and-Known-Bugs) page for release notes and known bugs._

This repository contains the model code and external links needed to build the UFS Medium-Range Weather Application, which  focuses on atmospheric behavior out to about two weeks. This application includes a user-friendly workflow, with pre-processing (preparation of inputs), a forecast model, and post-processing. The forecast model used in this application is the UFS Weather Model: https://github.com/ufs-community/ufs-weather-model/wiki

This wiki includes a [Getting Started](https://github.com/ufs-community/ufs-mrweather-app/wiki/Getting-Started) section that leads you through a quick example. It also includes a [Graduate Student Test](https://github.com/ufs-community/ufs-mrweather-app/wiki/Graduate-Student-Test%3A-MR-Weather-App-CCN-Experiment) based on that example. The Graduate Student Test is a way for students, postdocs and others to provide feedback on the usability of the code by running through a series of experiments and then filling out a questionnaire about the experience.

## Documentation and User Support
The UFS Medium-Range Weather Application User's Guide has more comprehensive information than this wiki, including links to scientific descriptions of the code and more thorough technical instructions.

You may want to look at different versions of the Medium-Range Weather Application depending on what you are trying to do:

| Version | Description |
| :---    | :--- |
| [Tag ufs-v1.0.0]( https://ufs-mrweather-app.readthedocs.io/en/ufs-v1.0.0) | Documentation for the most recent release and the version currently used in the [Getting Started](https://github.com/ufs-community/ufs-weather-model/wiki/Getting-Started) section and [Graduate Student Test](https://github.com/ufs-community/ufs-mrweather-app/wiki/Graduate-Student-Test%3A-Weather-Model-CCN-Experiment). |
| [Latest]( https://ufs-mrweather-app.readthedocs.io/en/latest/ ) | Documentation for the head of the development. This may have gaps and errors. | 

You can also get expert help through a community forum.

<a href="https://forums.ufscommunity.org/forum/medium-range-weather-application"><img width="700" alt="image_2002_mrw_support_forum" src="https://user-images.githubusercontent.com/3519281/74349054-e876d800-4d70-11ea-96cf-11c61047eaa5.png"></a>

### Users who only need to check out the latest code or certain tags can clone the repository without having a GitHub account:
```
% git clone https://github.com/ufs-community/ufs-mrweather-app
% cd ufs-mrweather-app
% git checkout develop (or tags)
% ./manage_externals/checkout_externals
```


