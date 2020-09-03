<p><img width="100%" height="auto" src="https://github.com/gitUmaru/Pathomatic/raw/master/assets/images/InitialLogo.png">

## Table of contents

1. [What is Pathomatic?](#what-is-pathomatic)
2. [What is Pathomatic for?](#what-is-pathomatic-for)
3. [What problem does Pathomatic solve?](#what-problem-does-pathomatic-solve)
4. [What design principles underlie Pathomatic?](#what-design-principles-underlie-pathomatic)

# Welcome to the Pathomatic Documentation!

### What is Pathomatic?
Pathomatic is an android (and hopefully soon iOS) application that helps a hospital technician to navigate a given microscope slide of cancer and digitally reconstruct for later review. The process is broken into two key steps: slide navigation, and slide reconstruction. Using TensorFlow machine learning the app gives a probability of how cancerous the region of image (ROI) is. The next step is take several localized images of that location and upload to our firebase storage. Once all the photos are taken you can send a request via email to our server and it can process the image stitching. Image Stitching is done through Microsoft Image Composite Editor.

### What is Pathomatic for?
Pathomatic is designed to do and help with the following items:
* Navigate a microscope slide of low to high grade ovarian carcinoma
* Digitally reconstruct microscope slides or only specific/targetted ROIs
* Allow hospitals without expensive scanner to scan microscope slide and send for further pathology review
* View real-time analysis of cancerous regions of a slide

### What problem does Pathomatic solve?
Typically offsite hospitals and hospitals located in sparsely populated towns don't have access to expensive microscope slide scanners. This app allows to effectively "scan" those slides which then enables you to email those images to other clinicians for second opinions, diagnosis', and further review.

> Pathomatic allows for easy access to scan microscope slides and lets anyone to focus on areas of interest


A quick view of the app:

![](https://raw.githubusercontent.com/gitUmaru/Pathomatic/master/README_images/dashboard.PNG)|![](https://github.com/gitUmaru/Pathomatic/blob/master/README_images/detect.PNG?raw=trueG)|![](https://github.com/gitUmaru/Pathomatic/blob/master/README_images/imageStitch.PNG?raw=true)|
:-------------------------:|:-------------------------:|:-------------------------:|
**Figure 4.1.** Dashboard| **Figure 4.2.** ML Image Classifier| **Figure 4.3.** Stitching Page|

### Further Investigations

There are a few features that are not implemented on the app that I would like to implement at some point. Please create a pull request if you wish to help out.

1. Object Detection (using tensorflow models API?)
2. Preserving slide hierarchy and areas of resolution<sup>1<sup>
3. On device image processing, stitching, and downloading
4. Retrain ML model on various magnifications and histotypes of cancer

<sup>1</sup>What I mean by this is that only certain areas of the slide will be scanned at higher scanned magnifications, hence higher resolution, currently the image stitching engine does not detect this. As such, I need to develop a way to fix this (super impose images on top?)
