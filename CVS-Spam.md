![image](https://github.com/user-attachments/assets/2f10ba8b-c085-4085-b5fc-8cbc7dcdf8d8)

# Introduction

- CVS Spam app by RocketGod (@rocketgod-git) https://betaskynet.com
- Original .cu8 files by @jimilinuxguy https://github.com/jimilinuxguy/customer-assistance-buttons-sdr

# Usage

- First get into Audio or Capture app and tune to the desired frequency
- Get back into CVS Spam
- Select one of the desired sounds, click on it to start playing it. Click on it to play it
- Click on chaos to continuously play random ones. Click on stop to stop

# Known limitations

- By default the app is using the last tuned frequency. If you want a message to play at a specific frequency each time, you can create an associated metadata in the CVSFILE directory. Metadata file is a file with the same name as the target .C16, but with .TXT extension. Sample rate is always 2000000 for CVS files.

Example metadata file for a 433MHz center frequency:

Aisle_Six_ENGLISH.TXT
```
sample_rate=2000000
center_frequency=433000000
```