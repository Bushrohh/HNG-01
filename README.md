profile card
<!-- What It Does -->
- Displays a user profile with name, bio, and avatar
- Shows the current epoch time in milliseconds, updating every second
- Lists social links (Twitter, GitHub, LinkedIn) that open in a new tab
- Shows hobbies and dislikes in separate lists

<!-- Accessibility Notes -->

- All images have meaningful `alt` text
- Social links have `aria-label` attributes for screen readers
- All interactive elements (links) are keyboard focusable with visible focus styles
- Color contrast meets WCAG AA standards throughout
- Hobbies and dislikes sections use `aria-labelledby` to connect headings to their lists

<!-- Responsive Behavior -->

- **Mobile (below 480px)** — avatar and content stack vertically and center-align
- **Tablet (481px–768px)** — two-column layout with tighter spacing
- **Desktop (769px+)** — avatar on the left, all content flowing to the right

