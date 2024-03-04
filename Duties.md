The smrtlink proxy has two duties:
- forward all requests from a SMRT Link web client to the SMRT Link server
- mirror (send duplicate) select project requests to the smrtlink-share app

## Project request mirroring

Project requests (i.e. requests from SMRT Link clients on the projects endpoint) are
what initiate any and all actions performed by the smrtlink-share app. However,
not all project requests require action on the part of the app
The only project requests that should be sent to the app are PUT, POST, and DELETE
requests.

### Projects endpoint

The projects endpoint is any URI prefixed with `/smrt-link/projects`. This includes
URIs like the following `/smrt-link/projects/<some-integer>`.