# tripmatcher
A quick overview of what to book where.
# Modern Travel - Trip Matcher Tool

An interactive supplier routing tool designed for travel advisors to quickly find the right supplier for every client trip.

## 📋 Overview

The Trip Matcher uses a conversational chat interface to guide travel advisors through key decision points, ultimately recommending the most appropriate suppliers based on trip type, budget, style, and other criteria.

## 🎯 Features

- **Conversational UI**: Natural chat flow with button-based selections
- **Multiple Product Categories**: 
  - Sun Vacations (all-inclusive & FIT)
  - Guided Tours (day trips & multi-day with style filtering)
  - Cruises (ocean, river, expedition with budget filtering)
  - Rail Journeys
  - Airfare (domestic & international)
  - Custom/FIT Trips
- **Smart Routing**: Context-aware supplier recommendations
- **Back Navigation**: Full back-button support to revise choices
- **Comprehensive Supplier Database**: 60+ suppliers with detailed descriptions, booking locations, and Slack channel references
- **Budget Filtering**: Dynamic filtering for ocean cruises by price tier
- **Professional Design**: Modern Travel brand styling with Black Mango font header

## 🏗️ Structure

### Main Product Categories

1. **Sun Vacations**
   - Resort Recommendations (coming soon)
   - Where to Book → All-Inclusive Packages or Air + Hotel FIT

2. **Guided Tours**
   - Day Trips/Sightseeing (7 suppliers)
   - Longer Tours → Adventure/Budget/Premium styles (3-5 suppliers each)

3. **Cruises**
   - Ocean → Budget filtering (14 suppliers)
   - River (6 suppliers)
   - Expedition (8 suppliers)

4. **Rail Journeys** (5 suppliers)

5. **Airfare**
   - Domestic (3 carriers)
   - International (4 commissionable suppliers)

6. **Custom/FIT**
   - Air + Hotel FIT (8 supplier options)
   - DMC Support (guidance & cheat sheet reference)

## 📊 Supplier Data

Each supplier entry includes:
- **Name**: Official company name
- **Where to book**: Booking platforms (DIRECT, SABRE VACATIONS, TOUR OPERATOR)
- **Slack channel**: Internal team reference for more information
- **Description**: Specialties, destinations, and key differentiators
- **Pricing** (cruises only): Budget tier indicators ($ to $$$$$)

### Example Supplier Entry
```javascript
{
    name: 'Intrepid Travel',
    pricing: '$$$',
    where: 'DIRECT',
    slack: 'TOURS',
    desc: 'Small-ship expedition sailing to Antarctica, Arctic, and Galápagos...'
}
```

## 🔄 Conversation Flow Example

```
User: Selects "Cruise"
Tool: "What type of cruise?"
User: Selects "Ocean"
Tool: "What budget range works for your client?"
User: Selects "Luxury ($$$$+)"
Tool: Shows 7 ultra-luxury ocean cruise suppliers with full details
```

## 🎨 Design

- **Brand Colors**: 
  - Modern Travel Taupe (#aaa296)
  - Sage Green accent (#d6ddaf)
  - Charcoal text (#3d3c3c)
- **Typography**: 
  - Headers: Black Mango (custom font)
  - Body: Proxima Nova
- **Responsive**: Works on desktop and mobile

## 📁 Files

- `trip_matcher.html` - Main tool (single-file application)
- `BlackMango-SemiBold_woff2webfont.woff2` - Custom header font
- `README.md` - This documentation

## 🚀 Installation

1. Download both files to the same directory
2. Open `trip_matcher.html` in any modern web browser
3. No server or dependencies required - runs entirely client-side

## 💡 Usage Tips

- Use the **Back** button to revise previous selections without starting over
- All suppliers are alphabetically sorted for easy scanning
- Click Slack channel tags to reference internal team channels for more info
- Use **Start Over** to begin a completely new search

## 🔮 Future Enhancements

- Resort recommendation quiz for Sun Vacations
- DMC supplier database integration
- Additional budget filters for tours and rail
- Destination-specific filtering for day trips
- Travel party size recommendations
- PDF export of supplier recommendations
- Comparison mode for side-by-side supplier evaluation

## 📝 Maintenance Notes

### Adding New Suppliers
Add to the appropriate section in the `suppliers` object:
```javascript
const suppliers = {
    sunVacation: { bookingOptions: [...], fitOptions: [...] },
    tours: { premium: [...], adventure: [...], budget: [...] },
    // etc.
}
```

### Updating Supplier Information
Find supplier by name and update fields. All suppliers are automatically re-sorted alphabetically.

### Adding New Product Categories
1. Add supplier array to `suppliers` object
2. Add option to main trip type menu
3. Create handler in `handleChoice()` function
4. Add result display logic to `showResults()` function

## 🏢 About Modern Travel

This tool is designed for internal use by Modern Travel advisors to streamline the supplier selection process and ensure consistent, high-quality recommendations for clients.

## 📄 License

Internal tool - Modern Travel proprietary.
