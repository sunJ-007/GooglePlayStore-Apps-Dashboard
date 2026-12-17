Google Play Store App Market & Monetization Analysis (Power BI)

An interactive market intelligence and app store analytics dashboard built in Microsoft Power BI analyzing 10,840+ Google Play Store applications across 33 categories, monetization models (Free vs. Paid), user ratings, review engagement, and install volume.

📌 Project Overview & Business Objective

Mobile app developers, product managers, and digital publishers need clear market benchmarks before launching or pricing an app on Android. This Power BI project transforms raw Google Play Store listing data into an interactive self-service dashboard that answers key commercial questions around:
• Market Saturation vs. Opportunity: Which app categories dominate total installs and catalog count, and where are underserved niches?
• Monetization Strategy (Free vs. Paid): How does pricing affect install reach, review volume, and average user ratings?
• User Sentiment & Engagement: What drives higher user ratings (1.0–5.0), and how strongly do review counts correlate with install tiers?
• Audience & Technical Compatibility: How are apps distributed across content ratings (Everyone, Teen, Mature 17+) and Android OS version requirements?

🛠️ Tech Stack & Power BI Architecture

• BI & Visualization: Microsoft Power BI Desktop (.pbix report structure with Fluent 2 theme styling and custom branding assets)
• Data Transformation (Power Query / M):
	• Cleaned string symbols (+, ,, $) from Installs, Reviews, and Price to cast them into numeric fields.
	• Standardized app Size values (converting M and k suffixes to a uniform numeric scale and isolating "Varies with device").
	• Handled anomalous/shifted rows (such as uncategorized entries like Life Made WI-Fi Touchscreen Photo Frame) and filtered invalid ratings (> 5.0 or 0.0 unrated entries).
• Data Modeling & DAX: Built calculated measures for Total Apps, Total Installs, Total Reviews, Average Rating, Free vs. Paid Share, and Estimated Paid App Revenue (Price × Installs).

📊 Dataset Overview & Analytical Dimensions

• Scale: ~10,840 app listings across 33 distinct Google Play categories (including FAMILY, GAME, TOOLS, BUSINESS, MEDICAL, PRODUCTIVITY, PERSONALIZATION, and FINANCE).
• Core Attributes Analyzed:
	• Engagement & Reach: Installs (from 1+ up to 1,000,000,000+) and Reviews
	• Quality & Sentiment: Rating (1.0 to 5.0 scale)
	• Monetization: Type (Free vs. Paid) and Price ($0.99 to $400.00)
	• Target Demographic & Specs: Content Rating, Genres, Size, Last Updated, and Android Ver

💡 Key Market Insights & Strategic Takeaways

1. Freemium Dominance in Reach: Over 92% of Play Store listings are Free, capturing the overwhelming majority of 100M+ and 1B+ install tiers (Communication, Social, Video Players, and Tools). Paid apps command higher average ratings among niche buyers (e.g., 
