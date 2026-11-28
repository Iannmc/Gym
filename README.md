Forge Athletic Club

A bold, dark-mode gym and fitness studio website with class booking, membership pricing and built-in fitness tools. Built with plain HTML, CSS and JavaScript in a single file, with no frameworks and no build step.

Sample content for demonstration. Names, prices, phone numbers and testimonials are placeholders.

Features
Class schedule and booking: Mon–Sun timetable, filter by class type, reserve and cancel spots, "My bookings" list saved in the browser
Membership pricing: Starter, Pro and Elite plans with a monthly/annual switch (20% off annual) and a demo M-Pesa join flow
Calorie and BMI calculator: Mifflin-St Jeor estimate, goal-based target and a protein/carbs/fat split
Interval timer: adjustable work, rest and rounds, with a progress ring, phase colours and beeps
Before/after slider: drag to compare Day 1 and Day 90
Programs, coaches, reviews and FAQ: scroll-reveal animations, animated counters, testimonial slider and accordion
Free-trial form: validation, Kenyan phone number check and a honeypot spam field
Responsive: works on phones, tablets and desktops, with a mobile menu and reduced-motion support
Tech
Area	Details
Markup / styling	HTML5, CSS variables, grid and flexbox
Scripting	Vanilla JavaScript (ES6+)
Fonts	Anton and Space Grotesk via Google Fonts, with system fallbacks
Storage	localStorage for bookings and membership, wrapped in try/catch
Animation	IntersectionObserver, CSS keyframes, Web Audio beeps
Forms	Netlify Forms attributes, fetch POST that fails silently when offline
Getting started
Download gym.html.
Open it in any modern browser. No install or server needed.

To preview with a local server instead:

bash
python3 -m http.server 8000
# then open http://localhost:8000/gym.html
Customising

Everything lives in gym.html.

Colours: edit the CSS variables in :root (--lime, --hot, --bg, and so on)
Fonts: change the Google Fonts <link> and the --head / --sans variables
Classes: edit the CL array in the schedule section of the script
Plans and prices: edit the PLANS array (prices are in KES)
Contact details, hours and copy: edit the HTML directly
Phone validation: change the PHONE regular expression for other countries
Deploying
Netlify: drag the file into Netlify Drop. The contact form works automatically through the data-netlify attribute.
GitHub Pages / any static host: rename the file to index.html and upload it.
Notes and limitations
Booking, payment and form submission are simulated. There is no backend, and the M-Pesa flow is a demo only.
Bookings are stored per browser and are not shared between devices.
Spots-left numbers are generated for demonstration.
Google Fonts need an internet connection. Without one, the site falls back to system fonts.
Sections

Programs · Class schedule · Coaches · Pricing · Free tools · Results · Member stories · FAQ · Contact

License

Free to use and adapt for your own projects. Replace the placeholder content before going live.
