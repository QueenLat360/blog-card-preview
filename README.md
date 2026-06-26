

The HTML file establishes the semantic layout of your webpage.

    <main> and <article class="card">: The <main> tag holds the primary content of the page. Inside it, <article> defines a self-contained, reusable piece of content (the preview card).

    <div class="card-image">: This holds the main preview graphic (icons/card.png).

    <div class="class-content">: This acts as a wrapper for all the textual details of the post. 

    <div class="badge"> and <time>: The badge highlights the topic ("Learning"), and the <time> element specifies the publication date in a machine-readable format using the datetime attribute.

    <h2><a href="#">: The title of the article is nested inside a link, making the heading clickable.

    <footer class="author">: Positioned at the bottom of the card, this semantic footer groups the author’s avatar image (icons/lat.jpeg) and their name together.

2. The Styling (styles.css)

The CSS controls the layout, the "Neo-Brutalist" design styling (with sharp borders and thick hard-shadows), and the interactive hover states.
Global & Layout Setup

    The Global Reset (*):
    CSS

    * { margin: 0; padding: 0; box-sizing: border-box; }

    This strips default browser margins and padding, ensuring that borders and padding don't accidentally push elements past their defined widths.

    Centering the Card (body):
    The body is set to a bright yellow background (rgb(240, 212, 57)) and uses CSS Flexbox (display: flex; justify-content: center; align-items: center;) combined with height: 100vh to perfectly center your blog card horizontally and vertically on the screen.

The Card Design

    The Container (.card):
    It has a fixed height of 500px and a white background. The unique visual style comes from a solid black outline (border: 1px solid #000) and a thick, offset, non-blurry shadow (box-shadow: 8px 8px 0px 0px #161515).

    The Hover Effect (.card:hover):
    When a user hovers over the card, it shifts slightly to the right using transform: translate(5.2px);. Because a transition: transform 0.2s is set on the base class, this movement looks smooth instead of sudden.

Content Elements

    The Badge (.badge): Given a darker yellow background, bold typography, and an inline-block display so it behaves like a neat pill tag.

    Images & Avatars (img, .avatar):
    The main imagery is handled here. The author's profile picture is targeted with .avatar, which uses border-radius: 50% to turn a square image into a perfect circle, and forces a size of 42px by 42px.

    Links (.class-content a):
    Links are stripped of their default blue underlines (text-decoration: none) and styled black. When hovered, the color smoothly shifts to a warm brown (rgb(110, 75, 10)).


Gemini is AI and can make mistakes.
