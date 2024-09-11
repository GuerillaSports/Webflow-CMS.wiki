# Podcasts

A podcast is a collection of episodes centered around a particular theme or topic. For example, Guerilla Sports' podcast *Hoops Your Daddy* features Liv Moods sharing her fiery opinions on everything NBA, especially the Denver Nuggets.

## Podcast Components

A podcast consists of five key components. Using *Hoops Your Daddy* as an example:

### Name

   Example: *Hoops Your Daddy*

### Logo

A square SVG logo that identifies the podcast.  
   <br/><img src="./podcasts/hoops_your_daddy_logo.svg" height="200px" alt="Hoops Your Daddy logo" />

### Title

Often the same as the podcast name.  
   Example: *Hoops Your Daddy*

### Description

A brief, engaging hook that excites the audience.  
   Example: *Liv Moods, known for her spicy takes, gives her opinion on all things NBA and Denver Nuggets.*

### Metadata

Information like sort order and discoverable links.  

- Spotify Link  
- Apple Link  
- Sort/Filter Order  
- Show on Website: A switch that enables the podcast to appear as a filter on the Podcasts landing page.  

<br/><img src="./podcasts/podcast-filters.png" width="100%" alt="Podcast filter on landing page" />

# Podcast Episodes

Refer to this example: [Referenced Episode](https://www.guerillasports.net/episodes-podcasts/hoops-your-daddy-008)

> [!NOTE]
> Podcast episodes are related to a **Podcast** as a child*.

## Podcast Episodes Components

### Episode Name

The unique title of the episode or the podcast name followed by the episode number. Naming should be consistent across episodes, but may vary between different podcasts.  
  Example: *Hoops Your Daddy 008*

### Date

The release or publish date of the episode.  
  Example: *05/12/2024*

### Podcast

The parent podcast to which the episode belongs. The podcast must be created first.
  Example: *Hoops Your Daddy*  
  <br/><img src="./podcasts/podcast-episode__parent.png" width="100%" alt="Parent podcast example" />

### Episode Number

The episode number, entered in the format `001`.  
  Example: *008*  
  <br/><img src="./podcasts/podcast-episode__episode.png" width="100%" alt="Episode number example" />

### Description

A brief, engaging description of the episode, intended to hook the audience. This description also serves as the SEO snippet for the episode.  
  Example: *GAME 4 DEN @ MIN. Liv Moods goes live from the Guerilla Sports Studios to break down Game 4 of the Round 2 Series between the Denver Nuggets and the Minnesota Timberwolves.*  
  <br/><img src="./podcasts/podcast-episode__desc.png" width="100%" alt="Episode description example" />

### Supporting Content

A rich-text body for additional content related to the episode.

### Thumbnail Image

A supporting image designed to hook the audience. The subject of the image should be placed on the **right side**, as the podcast logo may cover the left side.  
  <br/><img src="./podcasts/hoops_your_daddy_ep008_thumbnail.jpg" height="200px" alt="Episode thumbnail example" />

### Author

The main talent or creator of the podcast. For adding a new author, see [Authors](./Authors).  
  Example: *Liv Moods*

### Team-Ref

The team associated with the episode, allowing the team logo to appear on the thumbnail. For adding a new home team, see [Home Teams](./Teams#home-teams).  
  Example: *Denver Nuggets*  
  <br/><img src="./podcasts/podcast-episode__team-ref.png" height="200px" alt="Team reference example" />

\* **Child** means a podcast may have multiple **children** (episodes), but a podcast episode only has a single **parent** (the podcast). This is also know as a one-to-many relationship (from the podcast or **parent**), and a many-to-one relationship (from the episode or **child**).
