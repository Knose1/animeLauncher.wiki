This is the folder structure of the `episode` folder.
![Folder Structure](https://media.discordapp.net/attachments/375428181869592579/716260246384803850/unknown.png)

Each time you create a folder, you must add an `index.json` (no upper case) in it.

This is the format of the index.json :
```json
{
	"name" : "The name of your anime",
	"episodes" : 
	[
		{
			"episodeId" : 1,
			"localLink" : "the local link of the 1st episode",
			"links" : [
				"a remote link of the episode",
				"another remote link of the episode",
				"you can have between 0 and infinity remote link(s)"
			]
		},
		{
			"episodeId" : 2,
			"localLink" : "the local link of the 2nd episode (the value of \"episodeId\" has changed)",
			"links" : [
				"a remote link of the episode 2",
				"another remote link of the episode 2",
				"you can have between 0 and infinity remote link(s)"
			]
		},
		{
			"episodeId" : 3,
			"links" : [
				"The episode 3 is not yet downloaded that's why \"localLink\" is not defined"
			]
		}
	]
}
```