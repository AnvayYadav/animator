# animator

Animator is an interactive, browser-based application built with Gleam for UC Berkeley's CS 61A course. It features a custom interpreter that evaluates user-written Gleam code to generate animated geometric drawings in real time. Users can create and edit drawings, adjust their shape parameters and animation speed, and save custom drawings in a persistent browser-based library. The application also provides error feedback for invalid code and allows users to switch between predefined and custom drawings.

# Extension
Geometry Rush is a thirty-second arcade game inside Animator. Collect as many gold orbs as possible before the round ends. Each orb earns a point, and the timer keeps running. Laser Grid, Spiral Escape, and Diamond Chambers are authored as Gleam drawings and run through the existing interpreter. Players can also use Play Current Drawing to try their own source, with orb locations chosen near the drawing. The game explains when a custom drawing has no playable route.

The drawing's lines reveal, fade, and repeat as timed obstacles. Additional geometric outlines preview where they will appear, then briefly become dangerous as their strokes draw in. The pace and number of hazards rise with round time and score. Move with WASD or the arrows, and press Space to phase through both types of obstacles for one and a half seconds. The ability takes five seconds to recharge after it ends. The browser saves a separate best score for each dedicated map.
