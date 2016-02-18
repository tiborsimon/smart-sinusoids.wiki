__Smart Sinusoids__ is the easiest way to generate a _sine_ or _cosine_ signal in MATLAB. With this library there are almost infinite ways to describe and generate a sinusoid signals. 

# Smart Sinusoids

<img src="http://tiborsimon.io/images/smart-sinusoids/3d.png" width="600" />

The easiest way to generate a sine or cosine signal in MATLAB. With this library there are almost infinite ways to describe and generate a sinusoid signals. 

<a title="Latest version" href="https://github.com/tiborsimon/smart-sinusoids/releases/latest" target="_blank">
   <img src="https://img.shields.io/badge/version-v1.3.0-green.svg?style=flat" />
</a>
<a title="Goto article" href="http://tiborsimon.io/projects/TSPR0003/" target="_blank">
   <img src="https://img.shields.io/badge/article-read-blue.svg?style=flat" />
</a>
<a title="Goto discussion" href="http://tiborsimon.io/projects/TSPR0003/#discussion" target="_blank">
   <img src="https://img.shields.io/badge/discussion-join-orange.svg?style=flat" />
</a>
<a title="Dependency" href="#dependency">
   <img src="http://img.shields.io/badge/dependency-simple--input--parser-red.svg?style=flat" />
</a>
<a title="License" href="#license">
   <img src="https://img.shields.io/badge/license-MIT-green.svg?style=flat" />
</a>

## Dependecy
To use _ssin_ or _scos_, you need to download and add to your path <a title="Simple Input Parser" href="http://tiborsimon.io/projects/TSPR0002/" target="_blank"><b>Simple Input Parser</b></a> which is a package that allows you to create functions with a more convenient interface for the users.

## Features
- fast and easy signal generation
- flexible parameter handling
- arbitrary parameter configurations
- optional time vector generation

## Small examples

Say you want to generate a sinusoid signal with a given frequency, sample rate and number of samples. With the traditional way, you have to figure how you can compose the sinusoidal signal with the given parameters.

```
fs = 2000;
n = 60;
f = 300;

k = 0:n-1;
k = k*(1/fs);
s = sin(2*pi*f*k);
```

With __Smart Sinusoids__ this task is easier and faster:

```
s = ssin('f n fs', 300, 60, 2000)
```