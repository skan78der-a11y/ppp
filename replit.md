# Four.meme - Memecoin Launchpad

## Overview
This is a coin voting interface for Four.meme, a memecoin launchpad on BNB Chain. The site features an interactive voting system where users can vote for coins to earn rewards and prioritize listings.

## Project Structure
- `index.html` - Main HTML file with coin voting interface
- `*.css` - Stylesheet files (legacy)
- `*.svg`, `*.png` - Image assets and favicons
- `favicon-*.png` - Favicon files

## Features
- Interactive coin voting system
- Live vote feed showing recent votes with wallet addresses
- Progress bar visualization
- Auto-updating vote feed with simulated activity
- Responsive design for mobile and desktop
- Gradient styling matching Four.meme branding

## Replit Environment Setup
- **Language**: Python 3.12 (pre-installed)
- **Server**: Simple HTTP server serving static files
- **Port**: 5000 (configured for Replit webview)
- **Host**: 0.0.0.0 (allows Replit proxy access)
- **Cache Control**: Disabled via custom headers to ensure updates are visible
- **Workflow**: `web-server` runs `python3 server.py`
- **Deployment**: Configured for autoscale deployment

## Recent Changes
- 2025-11-12: GitHub import successfully configured for Replit environment
  - Python 3.12 confirmed available (no installation needed)
  - Created .gitignore for Python environment
  - Set up web-server workflow with webview output on port 5000
  - Configured deployment for autoscale (static site)
  - Verified all assets load correctly and site displays properly
  - Server already properly configured with cache-control headers and 0.0.0.0 binding
  - Website fully functional with voting interface, live feed, and responsive design
- 2025-11-12: Added "Powered by Four.meme" badge in header
  - Added badge next to the logo in top left header
  - Styled with dark background (#1a1b1f), rounded corners, and subtle border
  - Light gray text (#e5e7eb) matching the design aesthetic
  - Positioned with appropriate spacing (12px margin-left)
- 2025-11-12: Updated addresses and "Why vote?" section
  - Changed all wallet addresses from Solana format to Ethereum format (0x...)
  - Updated first bullet point: "Community support decides the next listing."
  - Updated second bullet point: "Vote and earn Four.meme XP — unlock perks & early access features."
  - Made "Four.meme XP" text bright neon green (#6CFF32) for emphasis
- 2025-11-12: Removed "Create Token" button from mobile header
  - Added CSS rules to hide all links/buttons containing "create-token" or "Create Token"
  - Enhanced JavaScript to specifically target and hide the mobile "Create Token" button
  - Mobile header now shows only logo and navigation icons
- 2025-11-12: Added responsive layout for mobile and desktop
  - Mobile (< 1024px): Vertical layout with purple circle on top, voting card below (original design preserved)
  - Desktop (≥ 1024px): Horizontal layout with purple circle on left, voting card on right
  - Smooth responsive transition with appropriate gap spacing (2rem mobile, 4rem desktop)
  - Both layouts maintain center alignment and visual balance
- 2025-11-12: Replaced green dots with profile pictures in Live Vote Feed
  - Replaced all small green indicator dots with circular profile pictures (32x32px)
  - Added profile images (images-2.png through images-13.png, excluding missing images-10.png)
  - Styled profile pictures with circular borders (2px solid rgba(108, 255, 50, 0.3))
  - Increased gap spacing from 0.5rem to 0.75rem for better visual balance
  - All 11 unique profile pictures used across 12 vote entries (images-2.png reused for last entry)
  - Maintained clean, modern design with consistent green accent color
- 2025-11-12: UI improvements to voting interface while maintaining original black theme
  - Removed English language selector button from header using JavaScript and CSS
  - Increased font size of "Vote to Prioritise Listing + Earn XP" subtitle (1-1.125rem)
  - Expanded Live Vote Feed from 4 to 12 notifications with varied timestamps
  - Added scrollable container to Live Vote Feed (max-height: 200px) with custom green scrollbar
  - Changed Live Vote Feed heading color to white (#fff) for better visibility
  - Added custom webkit scrollbar styling matching #6CFF32 brand color
  - Original site structure, black theme, and gradient animations preserved
- 2025-11-11: Successfully imported and configured for Replit environment
  - Python 3.12 already available (no installation needed)
  - Created .gitignore for Python environment
  - server.py already configured with cache-control headers on port 5000
  - Configured web-server workflow on port 5000 with webview output
  - Set up deployment configuration for autoscale
  - Verified website displays correctly with voting interface
  - All static assets (HTML, CSS, images, SVG) loading properly
