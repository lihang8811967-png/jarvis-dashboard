# JARVIS Dashboard

A stunning, cinematic holographic dashboard inspired by Tony Stark's JARVIS interface from Iron Man/Avengers.

## Features

### Visual Design
- 🌌 Dark blue holographic UI (#0a1628 background, #00d4ff cyan accents)
- ✨ Animated scan lines and grid pattern background
- 💫 Glowing borders and pulse animations
- 🎨 Google Fonts: Orbitron for headers, Share Tech Mono for data
- 📱 Responsive design optimized for 10" tablet landscape

### Panels

1. **CENTER - Deposit Monitor**
   - Large circular display with pulse ring animations
   - Real-time total deposits
   - Today's deposit changes

2. **TOP LEFT - GGB Financial**
   - Monthly deposit/withdrawal/expense breakdown
   - Net result calculation with color coding
   - Japanese language labels

3. **TOP RIGHT - Master List**
   - Task counts by category (Personal, GBST, GGB, GBIH)
   - Status indicators with blinking dots
   - Total task count display

4. **BOTTOM LEFT - Cron Status**
   - List of scheduled jobs with status (✅/❌)
   - Next run time countdowns
   - Error indicators

5. **BOTTOM RIGHT - Email**
   - Unread count with attention-grabbing styling
   - Latest email previews
   - From/subject display

6. **BOTTOM BAR**
   - Large Tokyo time clock (JST)
   - Current date
   - System status indicators (API, DB, SYNC)

### Sound Effects
- 🔊 Web Audio API synthesized sounds (no external files needed)
- 🎵 Page load: sci-fi startup chime
- ⏱️ Data refresh: soft tick (every 60s)
- ⚠️ Alert/error: warning buzzer
- 🔔 New notification: gentle ping
- 🖱️ Button click: UI click sound
- 🔇 Mute/unmute toggle button

### Data Sources

#### Mock Data (Embedded in HTML)
Default data is embedded directly in the JavaScript for instant display.

#### JSON Files (data/ folder)
- `deposit.json` - Deposit tracking data
- `ggb_financial.json` - GGB financial metrics
- `tasks.json` - Master list task breakdown
- `crons.json` - Cron job status and schedules
- `emails.json` - Email inbox data
- `system_status.json` - System health indicators

## Usage

### Quick Start
Simply open `index.html` in a modern web browser:
```bash
open /Users/jarvis/.openclaw/workspace/jarvis-dashboard/index.html
```

### Local Server (Recommended)
For better performance and to avoid CORS issues when loading JSON files:
```bash
cd /Users/jarvis/.openclaw/workspace/jarvis-dashboard
python3 -m http.server 8080
# Then open http://localhost:8080 in your browser
```

### Controls
- **🔊/🔇 Button (top-right)**: Toggle sound effects on/off
- **Auto-refresh**: Dashboard refreshes data every 60 seconds
- **Live Clock**: Updates every second

## Customization

### Updating Data
Edit the mock data in the HTML file or create real API endpoints to replace the mock data:

```javascript
// In the HTML file, find the mockData object:
const mockData = {
    deposit: { total: 14892.98, today: 2268.36 },
    // ... update values here
};
```

### Connecting Real Data
Replace the mock data loading with actual API calls:

```javascript
async function fetchDeposit() {
    const response = await fetch('/api/deposit');
    const data = await response.json();
    mockData.deposit = data;
    updateDeposit();
}
```

### Styling
All styles are embedded in the HTML file's `<style>` section. Key color variables:
- Background: `#0a1628`
- Primary accent: `#00d4ff`
- Positive values: `#00ff88`
- Negative values: `#ff4444`
- Warning: `#ffaa00`

## Technical Details

### Browser Compatibility
- Chrome/Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- Mobile browsers: ✅ Responsive

### Performance
- No external dependencies
- Minimal JavaScript
- CSS animations hardware-accelerated
- Web Audio API for sound (low overhead)

### Accessibility
- High contrast design
- Large, readable fonts
- Visual and audio feedback
- Keyboard navigation support

## Future Enhancements

Potential additions:
- Real-time WebSocket data streaming
- Chart visualizations (deposits over time, etc.)
- Alert configuration panel
- Dark/light theme toggle
- Export data functionality
- Mobile app wrapper

## License

Created for Thor (陈公子) by Jarvis AI Assistant.

---

**"Sometimes you gotta run before you can walk."** - Tony Stark
