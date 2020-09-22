## Update: we will need to re-deploy elsewhere (or find a new solution) after October 15th:

```
Dear Pivotal Web Services Free Trial user,
 
Since 2014, Pivotal Web Services (PWS) has been an important resource, serving a variety of your business needs in a convenient and easy way.
 
As VMware invests further across our Tanzu portfolio of offerings, we have decided to prioritize investment in other areas. To this end, we are announcing the End of Availability (EOA) for PWS with an effective date of January 31, 2021. To support this sunset, all trial accounts will be shut off no later than October 15th, 2020. Please ensure that your applications and other data are removed from the PWS system as soon as possible and before this date as we cannot ensure accessibility thereafter.
 
Thank you for using PWS. Please do not hesitate to let us know if you have any questions.
 
Sincerely,
 
The VMware Team
```

N.B. Elsewhere online I see dates later than October 15th for the End of Availability.

## Creating a new retro

You don't need to. Please use the same one each time. The url and password are in the topic of the Slack channel called tv_retro. If it's not empty, click 'Menu' -> 'Archive this retro'.

## Running the retro

Pivotal's blog post on using Postfacto: [How to Run a Really Good Retrospective](https://builttoadapt.io/how-to-run-a-really-good-retrospective-8982bd839e16)

Before we start to write post-its, make sure that we check whether the action items from last retro were done or not. These are persisted to future retro sessions. Mark them 'done' if we agree that they are done.

After the retro, make sure to 'archive' it (menu -> archive) so that it's blank for next time. Action items will remain, associated with the day of the retro you archived.

## Admin

https://tvs-retro.cfapps.io/admin/retros

The admin user is teachingjobs@digital.education.gov.uk and the password is the same as that for the retro. 

## Technical details

[Postfacto GitHub documentation](https://github.com/pivotal/postfacto/blob/master/README.md)

[Deployment documentation](https://github.com/pivotal/postfacto/blob/master/deployment/README.md)

Note: I deployed this using cf-cli. I had to remove the GovUK Paas api endpoint with `cf api --unset` and then set the api endpoint as `https://api.run.pivotal.io` when requested.

We are using a year-long free trial of Pivotal Web Services to host this website, under David Mears' digital education account. This is manageable [here](https://console.run.pivotal.io/organizations/0e69c691-2b94-42de-8ea0-4c2c4c351e07) with said account. I have also invited Mili Malde's and Joseph Hull's email addresses. The year began on April 20th 2020.