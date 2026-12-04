Apple Social Media & Marketing Analysis (Excel)

An end-to-end analysis of Apple's social media performance across four platforms and five marketing campaigns, built in Excel with PivotTables, Power Query, formulas and charts.

Author: Sonakshi Mathur 

1. Project overview

The goal is to understand how Apple's content performed on Instagram, LinkedIn, Twitter and YouTube, which hashtags and content types work best, which campaigns were most effective, and how follower growth relates to ad spend. The project ends with clear recommendations for Apple's marketing team.

2. Dataset

The Excel workbook has three source sheets:

Sheet	Rows	Description
Posts	300	One row per post: platform, date, content type, hashtags, likes, shares, comments, clicks, reach, impressions, campaign
Engagement Summary	200	Weekly platform records (3 Jun 2024 to 12 May 2025): new followers, unfollows, total followers, ad spend
Campaign Metadata	5	Campaign name, start and end date, objective, ad spend

3. Tools and techniques
Excel PivotTables and PivotCharts
Power Query (Remove Duplicates, Unpivot Columns)
Formulas: TRIM, DATEVALUE, AVERAGEIFS, COUNTIFS, SUMIFS, INDEX/MATCH, RANK, CORREL
Conditional formatting, combo, line, bar and scatter charts, moving average

4. Key definitions
Engagement rate = (Likes + Shares + Comments) / Impressions, calculated per post. Platform and content-type results are averages of post-level rates.
Net followers = New followers - Unfollows. Growth rate = Net followers / Total followers.
ROI = Total engagements / Ad spend x 1,000.
Campaign uplift = Average engagement rate during the campaign / average engagement rate in the equal-length period before it - 1.

5. Workbook structure
Sheet	Purpose
Posts, Engagement Summary, Campaign Metadata	Original source data (not edited)
PostsData_Clean	Cleaned posts table (one row per post, with Hashtag1, Hashtag2, Engagements, Engagement Rate)
Hashtag_long	Long table, one row per post-hashtag pair (567 rows), used only for hashtag pivots
T2, T2_Top10	Task 2: engagement analysis
T3	Task 3: platform analysis
T4	Task 4: hashtag and content strategy
T5	Task 5: campaign effectiveness
T6	Task 6: follower retention and loyalty

Why two post tables? A pivot by hashtag needs all hashtags in one column, so Hashtag_long repeats posts with two hashtags. Using it for platform or campaign totals would double count them, so those results use PostsData_Clean.

6. Tasks and key findings
Task 1: Data preprocessing and cleaning
Checked duplicates on PostID and full rows: 0 duplicates found.
Trimmed platform names (4 clean names).
Converted mixed date formats to one date type (yyyy-mm-dd).
Formatted numeric columns (Likes, Shares, Comments, Clicks, Reach, Impressions, Ad Spend).
Split hashtags into separate tags and built the 567-row hashtag table.
Data quality: 10 posts have Reach higher than Impressions and 7 have very low Reach. They were flagged and kept, because engagement rate uses Impressions.

Task 2: Engagement analysis
Average engagement rate: Twitter 13.89%, LinkedIn 12.41%, Instagram 11.78%, YouTube 11.22%.
Top post by engagement rate: A82 (LinkedIn video, 49.05%).
#iPhone16Launch has the highest average clicks (1,811). #AppleEvent is the most used hashtag (80 posts) but has below-average engagement (11.85%).

Task 3: Platform analysis
Twitter leads on engagement rate and net new followers (303,407). YouTube has the highest follower growth rate (1.42%) with the lowest ad spend. LinkedIn spends the most but has the lowest growth rate (0.94%).
Recommendation: keep a multi-platform strategy rather than focusing only on YouTube and Instagram.

Task 4: Hashtag and content strategy
Video is the best content type (13.93% engagement rate) and leads on Instagram, LinkedIn and YouTube.
Twitter's best type is Image (17.98%), but the sample is small, so carousels and videos are safer.
Images perform worst on Instagram (9.22%).

Task 5: Campaign effectiveness
Sustainability Awareness Drive has the best ROI (21,997 engagements per 1,000 spend) and the strongest follower growth (137,705 net new followers).
Only the MacBook Air campaign raised engagement rate during the campaign (+11.8%).
September 2025 cannot be measured on uplift or followers (no "before" posts and no follower data after May 2025).

Task 6: Follower retention and loyalty
Peak week of follower gain: 22 July 2024 (32,218 net new followers).
A 3-week moving average shows steady growth with no clear long-term rise or fall.
Ad spend and net followers are almost unrelated (correlation about 0.02 across platform-weeks, 0.21 for weekly totals).

7. Recommendations
Keep a multi-platform strategy: Twitter for announcements and engagement, YouTube for efficient growth, review the LinkedIn budget, improve Instagram content.
Make video the main format on Instagram, LinkedIn and YouTube.
Pair high-engagement hashtags (#AppleWatchUltra2, #HealthTech, #ShotOniPhone) with #iPhone16Launch for clicks.
Learn from the Sustainability Awareness Drive and review spend on the iPhone 16 and MacBook campaigns.
Do not raise ad budgets just to gain followers.

8. Limitations
Small samples for some hashtags, content types and campaign periods, so results are directional.
Incomplete comparison periods (iPhone 16 "before" period starts before the data begins; September 2025 has none).
Weekly follower data ends on 12 May 2025 and some platform-weeks are missing or have more than one record.
The Engagement_Uplift column in Campaign Metadata could not be reproduced from the post data, so uplift is calculated directly from posts.
The weekly sheet has its own Engagement_Rate column that was not used, because its formula is not documented; the post-level definition from the brief is used throughout.
Correlation does not prove cause and effect.

9. How to use this workbook
Open the Excel file and go to the sheet of the task you want to review (T2 to T6).
Each of these sheets holds the pivots, tables and charts for one task.
To refresh after changing source data, use Data > Refresh All.

10. Files
Apple Marketing basket data.xlsx: the analysis workbook
README.md: this file
