# surBing - Design and Planning Document

## System Architecture

## Overview
![image](https://postfiles.pstatic.net/MjAxOTEwMTlfMTk2/MDAxNTcxNDU5ODM3MDgz.l3FQvbZZLNtUZr_oEUbGjNPQRAWBjYP6SiNmiXLapE8g.cct7djVVvyCcyQ98FQ_5sWpSfYhAoCA7Rcl3480d7tsg.PNG.stella990310/스크린샷_2019-10-19_오후_1.36.03.png?type=w773)
The overall architecture is based on MVC(Model-View-Controller) pattern.
React & Redux app has a role of View part.
Django app has a role of Model part.
View and Model communicates through the controller with HTTP protocol. Axios will handle the interaction between frontend and backend.
Each components of the system are discussed in detail in the below sections.


// Flux diagram
![image](https://postfiles.pstatic.net/MjAxOTEwMTRfMjU2/MDAxNTcxMDM3NjQ1MjQ0.lqQAL69xlqnX7clxFhlPsdjMK6hzat851HGJFR9Q-lgg.n3gfRAZpGQIZhJf2JJ3XsUZMIoiJD1FwOKRlmjKMYssg.JPEG.stella990310/1111.jpeg?type=w773)
![image](https://postfiles.pstatic.net/MjAxOTEwMTRfMTE3/MDAxNTcxMDM3NjQ1NTIx.KFnsa4jU9z2_jjkXmomxXwqzZDUugi5d74mTEk_9bWkg.dCdqVPmjhXz3fv1jQOWnpJ89PhRCJcQn57xQX_mqs4gg.JPEG.stella990310/2222.jpeg?type=w773)
![image](https://postfiles.pstatic.net/MjAxOTEwMTRfMTk1/MDAxNTcxMDM3NjQ1MzIx.Ysl1LbmpZkNTobhF0CkMtBY0XoWDutENKLC1MpL6hqkg.-xpz1O5UByZ7F9CClva9qbg718v_fOyVwCtFQGHRFOsg.JPEG.stella990310/3333.jpeg?type=w773)
## Design Details
![image](https://postfiles.pstatic.net/MjAxOTEwMTRfMjMx/MDAxNTcxMDM3MDcwOTgw.lSPs9Jzcpdmo0vdLGlTME7WLXAtW-Xg8p5Yy0hA9glYg.zweQ9N2dMKJIS7cUEPEaqPPQ38Ppyr1gkSrRUDQDqwAg.JPEG.stella990310/191014.jpg?type=w773)

## Implementation Plan


## Testing Plan