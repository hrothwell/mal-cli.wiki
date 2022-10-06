## General usage (anime.exe)
- `anime -h` - show the help menu
- `anime random -u hone_the_rat -l plan_to_watch` - select a random anime from hone_the_rat's plan to watch list
- `anime login` - authorize the application via MAL to gain extra commands. ideally only needed once but potentially needed to reauthorize if oauth refresh token expires
- `anime suggest -l 50` - requires login. suggest up to 100 anime (MAL seems to return the same list always, not a CLI issue)
- `anime refresh` - requires login. manually refresh your oauth tokens. Refreshing should also manually happen anytime MAL returns a 401 for a call using oauth

## Dev usage (handy to run without creating entire image)
does not include "anime" prefix 
- gradle: `.\gradlew run --args="command"`
- built jar
  - `.\gradlew clean build`
  - `java -jar build\libs\anime-cli-1.0.SNAPSHOT-all.jar command`
- scripts:
  - `.\gradlew clean build`
  - `build\install\anime-cli\bin\anime-cli command` or `build\install\anime-cli\bin\anime-cli.bat command`


