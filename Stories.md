# Story Types

Story types help organize content into categories. Examples include:

- Post-game Report
- Practice Report
- Coach's Presser

Story types can be global, meaning they apply to multiple sports (e.g., Post-game Report), or they can be specific to a particular sport (e.g., Morning Skate for Hockey).

## Story Type Components

Each story type consists of the following elements:

### Name

The name of the story type, typically broken into two parts:  
  Example: *Post-game Report*

### Blue Text

While not always blue, this is the top text colored by the team’s main color (or blue if no team is provided). For a Post-game Report, always ensure a team is provided to avoid audience confusion.  
  Example: *Post-game*  
  <br/><img src="./stories/post-game-report-thumbnail__blue-text-highlight.png" height="300px" alt="Post-game Report thumbnail with blue text highlight" />

### Outlined Text

The second half of the story type name.  
  Example: *Report*  
  <br/><img src="./stories/post-game-report-thumbnail__outlined-text-highlight.png" height="300px" alt="Post-game Report thumbnail with outlined text highlight" />

### Grouping

Story types can be grouped with other story types for organizational purposes. For instance, you might group Pre-game and Post-game reports under a broader category like "Game Report."  
  Example: *Game Report*  

- This allows you to group both Pre-game and Post-game reports together instead of separately.

# Stories

Stories are the core content pieces, always centered around a main video. A story may optionally use a story type, which helps with filtering, rich thumbnail generation, and metadata enrichment.
> [!NOTE]
Each story <span style="color: #ed4337;">requires a specific YouTube video</span> to be referenced but does not need to belong to a story type.

## Stories with and without Story Types

| With a **Story Type** | Without a **Story Type** |
| --------------------- | ------------------------ |
| <img src="./stories/post-game-report-thumbnail.png" height="200px" alt="Story with story type thumbnail"/> | <img src="./stories/story-thumbnail.png" height="200px" alt="Story without story type thumbnail" /> |

## Story Components

Refer to the following example story: [Referenced Story](https://www.guerillasports.net/episodes-stories/deion-sanders-not-happy-despite-first-win)

Each story consists of the following elements:

### Name

A descriptive title summarizing the story's content.  
  Example: *Deion Sanders not happy despite first win*

### Home Team

References a home team to enrich the story with data like team logo, main color, and league. To add a home team, see [Home Teams](./Teams#home-teams).  
  Example: *Colorado Buffaloes*  
  <br/><img src="./stories/story-post-game-cu-buffs__team.png" height="300px" alt="Home Team example" />

### Opponent

If the story covers a game, select the opposing team. To add an opponent, see [Opponent Teams](./Teams#opponent-teams).  
  Example: *North Dakota State*  
  <br/><img src="./stories/story-post-game-cu-buffs__opponent.png" height="300px" alt="Opponent example" />

### Date

The story’s publication date.  
  Example: *08/29/2024*

### Story Type

The associated story type, if applicable.  
  Example: *Post-game Report*  
  <br/><img src="./stories/story-post-game-cu-buffs__story-type.png" height="300px" alt="Story type example" />

### Story Title

**NEW**
Custom story titles are now parsed by a custom script to be automatically formatted to look exactly like pre-determined story-types!

A custom title for the story, allowing for one-off types without needing to create a new story type.

### Pre-game or Post-game

Indicate whether the story covers pre-game, post-game, or neither. If a score is included, it will display only for post-game stories.  
  Example: *Post-game*  
  <br/><img src="./stories/story-post-game-cu-buffs__post-game.png" height="300px" alt="Post-game selection example" />

### Feature

Toggle if the story should be featured at the top of the landing page.

### Exclusive Interview Name

If the story is an exclusive interview, provide the interviewee's name.

### Author

The author or curator of the story. To add a new author, see [Authors](./Authors).  
  Example: *Jay Boersma*

### Score Home & Score Away

Enter the scores for the home and away teams, respectively.  
  Example:  

- Score Home: 31  
- Score Away: 26  
  <br/><img src="./stories/story-post-game-cu-buffs__post-game.png" height="300px" alt="Score example" />

### YouTube URL

The YouTube video around which the story is centered.  
  Example: <https://youtu.be/sKWG3fGmWGI>  
  <br/><img src="./stories/story-youtube-video.png" width="100%" alt="YouTube video example" />

### BlurHash

Ignore this field for now—this is part of an ongoing experiment.
