# Teams

Teams are considered **Architectural or Supporting Content**. If a piece of content (e.g., a [Story](./Stories)) references a specific game, one or more teams should be selected when building that content to include the team's logo, league, name, and colors.

> [!NOTE]  
> The naming convention for **Home** teams and **Opposing** teams may be confusing. As Guerilla Sports scales beyond Denver sports, this is likely to change.

# Home Teams

The **Home Team** of a piece of content (e.g., a [Story](/Stories.md)) implies favorability. As mentioned above, this is subject (and likely) to change. Selecting a *Home Team* brands that content with the team's colors and logo. Notice the branding in the story below.  
<br/><img src="./stories/story-post-game-cu-buffs.png" width="100%" />

> [!WARNING]  
> Due to the original site architecture, a developer is currently required (as of Sep. 2024) to add a home team.

## Home Team Components

Referred Team: [CU Buffs](https://cubuffs.com/sports/football)

### Name

The full name of the team.  
Example: For the *CU Buffs*, the name should be *Colorado Buffaloes*.

### Logo

The team's logo.  
> [!WARNING]  
> When searching for the logo, ensure it has adequate [clearspace](https://kokolv.medium.com/how-to-design-clear-space-for-a-logo-291359020819#9c00).

<br/><img src="./teams/cu-buffs__logo.png" width="100%" />

### City

The team's origin city.  
Example: **Boulder**.

> [!NOTE]  
> If the team represents a state, use that state as the location.  
> Example: *Colorado* Avalanche.

### Nickname

A shorthand version of the name that is **widely** recognizable.  
Example: The **CU Buffs**.

> [!NOTE]  
> While the **Colorado Avalanche** can be nicknamed the **Avs**, **Avalanche** is a more suitable nickname.

<br/><img src="./teams/cu-buffs__nickname.png" width="100%" />

### Label

The primary color of the team. This color brands the content and is also used as the **background-color** for the team's [Nickname](./Teams#nickname).  
Example: The CU Buffs' main color is  
<br/><img src="./teams/buffs-color.png" width="10px" /> `#cfb87c`.

<br/><img src="./teams/cu-buffs__label-color.png" width="100%" />

> [!WARNING]  
> Please also refer to the [Label Text Color](./Teams#label-text-color) for important accessibility information.

### Label Text Color

This component is crucial to maintaining [web accessibility standards](https://www.w3.org/WAI/WCAG21/Understanding/contrast-enhanced.html). Use the [contrast checker](https://webaim.org/resources/contrastchecker/) to ensure the background color (the [Label](#label) color) is accessible with the foreground color (label text color).  
Example: The CU Buffs' color is `#cfb87c`. According to the [Color Contrast Checker](https://webaim.org/resources/contrastchecker/), white is **not** an accessible foreground color, whereas black is. Therefore, the label text color for the CU Buffs is black (`#000000`).

| Not an Accessible Color Contrast | Accessible Color Contrast |
| ------------------------------- | ------------------------- |
| <img src="./teams/contrast-fail.png" width="100%" alt="Failed color contrast" /> | <img src="./teams/contrast-pass.png" width="100%" alt="Passed color contrast" /> |

Notice the use of white for the Avalanche's label text color, vs the use of black for the bronco's label text color:
<br/><img src="./teams/text-color-example.png" width="100%" />

### League

Select the league to which the team belongs. This helps with sorting and filtering.  
Example: **Big 10 (B10)**.

> [!NOTE]  
> As of Sep. 2024, a developer is required to add a new league to the dropdown.

# Opponent Teams

As mentioned earlier, the distinction between home and opponent teams implies favorability.

## Opponent Team Components

Referred Team: [North Dakota State](https://gobison.com/sports/football)

### Name

The full name of the opponent team.  
Example: **North Dakota State**.

### Logo

The team's logo.  
> [!WARNING]  
> Please refer to the [Home Team Logo](#logo) section above for guidance on logo clearspace.

<br/><img src="./teams/cu-buffs__opp-logo.png" width="100%" />

### City

The team's origin city.  
Example: **Fargo**.

For more information, refer to the [Home Team City](#city) section.

### Nickname

A well-known shorthand for the team.  
Example: **ND State**.

For more details, see [Home Team Nickname](#nickname).

### League

The league the team belongs to.  
Example: **Big 10 (B10)**.

For more details, see [Home Team League](#league).
