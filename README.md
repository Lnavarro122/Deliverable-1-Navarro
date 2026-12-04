# Deliverable-1-Navarro
https://lnavarro122.github.io/Deliverable-1-Navarro/

My intended project context and audience--
Lake City trails is a community site for guests and visitors who want to keep up with the happenings surrounding our events. Also to reach us at the Visitor Center


Reset strategy--
I chose three reset rules that was intended to show how defaulting browsers create inconsistencies within your browser.
1. *,*::before, *::after {box sizing: border-box; }: I used this so the padding and borders had consistent width sizes that I set for them throughout. Also this didn't create overflow at narrow a screen.
2. used margin: 0; I did this to remove the uneven margins that come with the browsers. I can control the spacing of it.
3. font: inherit. This was done because input, button and select don't get page font by default because of their form controls.

Tokens--
All tokens are listed under :root and in the html S2 Token inventory where they are pictured and explains what the use each one is for. Tokens have been used for my Lake City Trails from my deliverable 5 deliverable
Colors: page, surface, text, muted, border, action, action text, focus, link
Spacing: --space-1, --space-2. --space-3
Sizing: --measure, --page-lg, --box-shadow
Typography: --font-body,--font-heading, --text-s, --text-h1, --text-h2, --text-h3, --line-height

Fonts---
-Body: Verdana, Tahoma, sans-serif
-Headings: Georgia, "Times New Roman", serif
-Weights: normal weight is 400 for body and bold 700 weight is used for labels and headings.
-Source and licenses: No fonts needing licenses
-Fallback plan: If Verdana fails, it will fallback on Tahoma then it will fall on san-serif. For Headings Georgia falls back to Times New Roman then serif.
Responsive sizing: h1 and h2 use clamp() to grow when the user grows the screen. Measure is used so lines don't get too long


Alternate theme--
Winter trails is the .theme-alt I used. It still has it's values it inherited although the it changed the way the link is displayed, surface, action, focus and the borders.

Component usage--
.button-1: I had a much bigger shadow at first but then preferred the muted click when you sign up
.btn: This navigated you to View all events
Disabled button: The label reads sign up is closed on this one and the screen won't allow you to click.
Raised card:
Notice:
Exception:

Accessibility and contrast
Both theme met passed the WebAIMcontrast checker One failure that is talked more about in testing
Controls: Fields are labels and buttons are readable throughout both themes

Test 1: Responsive
Condition: 320, 768, 1280px
Expected: Made sure cars, boxs dont stack, no overflow, 
Observed: I observed there to be no stacking although the sign up box did get close, but I felt like it didn't stack at 320. At 768 and 1260px the tables were center.
What changed/ needs to change: 

Test 2: Zoom
Condition: 
Expected:  
Observed: 
What changed/ needs to change: 

Test 3: Zoom
Condition: 
Expected:  
Observed: 
What changed/ needs to change: 

Test 4: Contrast
Condition:  webAIM check both themes
Expected:  Passes 4.5
Observed: I switched my previous orange color to #b35f00 because it was the focus outline which was hard to see because it was on the light background I already have. Outlines need to be at a 3:1 and it was at a 1.5:1 and failed. I went ahead and changed the button darker too as well as the focus outline. Button was now a 5.7:1 and the outline was a 3.8:1 passing boths tests.
What changed/ needs to change: changed the colors for both outline and button to make them both pass.

Test 5: Font fall back 
Condition: Make font fail so it falls back on Tahoma
Expected:  Verdana fails and falls back to Tahoma
Observed: In observed it being switched over to Tahoma when Verdana failed due to it being mispelled.
What changed/ needs to change: 

Test 6: Validation
Condition: CSS and HTML validator test
Expected:  No errors found
Observed: When I tested in both I got no errors for both
What changed/ needs to change: 

Test 7: Publication
Condition: Published URL in a private window
Expected:  Buttons, links and controls work smoothly in private window
Observed: I tested this in a private window and found no issues with the controls.
What changed/ needs to change: Nothing

Code Defense:
A lot of these tokens were created in Deliverable 5 where I used the Lake City Trails website and walk through different features of what it is. I got bored of seeing the colors from the previous 5 deliverable so I made it a more olive tone.
For the alt them my --color-action had two different values because they sat in two different place :root one was #656a45 and the alt theme was #1f6391. This then overrides the original color and keeps the blue color for the remainder because the button was also blue and had a --color-action value. I found out how important the contrast test was. I haven't failed the contrast test before and could see a huge difference after switch to the olive green color and now find myself leaning towards those darker easy to see colors for the rest of the build.

AI disclosure: I asked Claude by Anthropic a question regarding a winter alternative theme and got token suggestions

Me:"Make a winter alternative css tokens for --color-page, surface, link, border, action, and focus"

Response:Here's an icy winter set of tokens. It swaps the warm cream for a frosted blue-white and uses cool blues everywhere else:

css
/* Winter theme */
:root[data-theme="winter"] {
  --color-page:    #eaf1f7; /* frost: pale blue-white page background */
  --color-surface: #ffffff; /* snow: cards and panels */
  --color-link:    #1d5486; /* deep lake blue */
  --color-border:  #6a7f94; /* slate ice: control borders */
  --color-action:  #1f6391; /* glacier blue: primary button fill */
  --color-focus:   #0e3a5c; /* midnight blue: focus ring */
}
