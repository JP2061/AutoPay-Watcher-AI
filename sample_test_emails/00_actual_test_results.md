
## Expected AI Extraction Results

| File | Subscription Name | Price | Billing Cycle | Renewal / Trial Date | Cancellation Policy | Notice Amount | Notice Unit |
|---|---|---:|---|---|---|---:|---|
| 01_target_circle_360.eml | Target Circle 360 | 49 | yearly | 2-Sep-27 | cancel your membership renewal any time before your renewal date | NULL | NULL |
| 02_spotify_premium.eml | Spotify Premium | 14.99 | monthly | 20-Oct-27 | cancel at least 48 hours before the upcoming renewal | 48 | hours |
| 03_netflix_standard.eml | Netflix Standard | 17.99 | monthly | 15-Nov-27 | end your membership before the next payment is processed | NULL | NULL |
| 04_canva_pro.eml | Canva Pro | 119.99 | yearly | 10-Dec-27 | complete cancellation no later than 3 days before the scheduled renewal | 3 | days |
| 05_hulu.eml | Hulu | 9.99 | monthly | 8-Jan-28 | cancel before the trial ends | NULL | NULL |
| 06_audible_premium_plus.eml | Audible Premium Plus | 14.95 | monthly | 14-Feb-28 | cancel at least 24 hours before the trial expiration | 24 | hours |
| 07_super_duolingo.eml | Super Duolingo | 83.99 | yearly | 5-Mar-28 | turn off automatic renewal at least one week in advance | 1 | weeks |
| 08_disney.eml | Disney+ | 15.99 | monthly | 12-Apr-28 | disable recurring billing before your membership renews | NULL | NULL |
| 09_adobe_creative_cloud.eml | Adobe Creative Cloud | 59.99 | monthly | 9-May-28 | submit a cancellation request at least 72 hours before renewal | 72 | hours |
| 10_headspace.eml | Headspace | 69.99 | yearly | 1-Jun-28 | cancel prior to your renewal date | NULL | NULL |
| 11_youtube_premium.eml | YouTube Premium | 13.99 | monthly | 18-Jul-28 | cancel no less than 48 hours before the payment is processed | 48 | hours |
| 12_masterclass.eml | MasterClass | 120 | yearly | 30-Aug-28 | cancel at least two weeks before the renewal date | 2 | weeks |
| 13_paramount_premium.eml | Paramount+ Premium | 12.99 | monthly | 17-Sep-28 | cancel at least 48 hours before renewal | 48 | hours |
| 14_notion_plus.eml | Notion Plus | 10 | monthly | 12-Oct-28 | turn off automatic renewal before the next billing cycle begins | NULL | NULL |
| 15_grammarly_pro.eml | Grammarly Pro | 30 | monthly | 4-Nov-28 | complete cancellation at least 3 days before renewal | 3 | days |
| 16_microsoft_365_personal.eml | Microsoft 365 Personal | 99.99 | yearly | 28-Dec-28 | turn off recurring billing at least five days before renewal | 5 | days |
| 17_linkedin_premium_career.eml | LinkedIn Premium Career | 39.99 | monthly | 5-Jan-29 | cancel two days before the trial expires | 2 | days |
| 18_walmart.eml | Walmart+ | 98 | yearly | 28-Feb-29 | cancel the membership at any point before renewal | NULL | NULL |
| 19_crunchyroll_mega_fan.eml | Crunchyroll Mega Fan | 11.99 | monthly | 23-Mar-29 | submit cancellation at least 72 hours ahead of renewal | 72 | hours |
| 20_squarespace_personal.eml | Squarespace Personal | 192 | yearly | 30-Apr-29 | cancel at least seven days before renewal | 7 | days |


## Normalized dashboard preview of email samples after AI Analysis
1.
{
"service_name":"Target Circle 360"
"record_type":"subscription"
"amount_cents":4900
"currency":"USD"
"frequency":"Yearly"
"renewal_date":"2027-09-02"
"trial_end_date":NULL
"cancellation_deadline":NULL
"cancellation_instructions":"Cancel any time before the renewal date to prevent another paid period."
"notes":"Could not calculate a recommended cancellation date: Cancellation notice is unknown, review the policy."
}

2.
{
"service_name":"Spotify Premium"
"record_type":"subscription"
"amount_cents":1499
"currency":"USD"
"frequency":"Monthly"
"renewal_date":"2027-10-20"
"trial_end_date":NULL
"cancellation_deadline":"2027-10-17"
"cancellation_instructions":"Cancel at least 48 hours before the upcoming renewal."
"notes":"Recommended cancellation date: October 17, 2027. Includes a 1-day safety buffer. This is a recommendation, not a guranteed deadline.\nAI-reported notice: 48 hours before renewal. Not a verified deadline."
}

3.
{
"service_name":"Netflix Standard"
"record_type":"subscription"
"amount_cents":1799
"currency":"USD"
"frequency":"Monthly"
"renewal_date":"2027-11-15"
"trial_end_date":NULL
"cancellation_deadline":NULL
"cancellation_instructions":"End your membership before the next payment is processed."
"notes":"Could not calculate a recommended cancellation date: Cancellation notice is unknown, review the policy."
}

4.
{
"service_name":"Canva Pro"
"record_type":"subscription"
"amount_cents":11999
"currency":"USD"
"frequency":"Yearly"
"renewal_date":"2027-12-10"
"trial_end_date":NULL
"cancellation_deadline":"2027-12-06"
"cancellation_instructions":"Cancel no later than 3 days before the scheduled renewal."
"notes":"Recommended cancellation date: December 06, 2027. Includes a 1-day safety buffer. This is a recommendation, not a guranteed deadline.\nAI-reported notice: 3 days before renewal. Not a verified deadline."
}

5.
{
"service_name":"Hulu"
"record_type":"subscription"
"amount_cents":999
"currency":"USD"
"frequency":"Monthly"
"renewal_date":"2028-01-08"
"trial_end_date":NULL
"cancellation_deadline":NULL
"cancellation_instructions":"Cancel before the trial ends to avoid another paid period."
"notes":"Could not calculate a recommended cancellation date: Cancellation notice is unknown, review the policy."
}

6.
{
"service_name":"Audible Premium Plus"
"record_type":"subscription"
"amount_cents":1495
"currency":"USD"
"frequency":"Monthly"
"renewal_date":"2028-02-14"
"trial_end_date":NULL
"cancellation_deadline":"2028-02-12"
"cancellation_instructions":"Cancel at least 24 hours before the trial expires to avoid another paid period."
"notes":"Recommended cancellation date: February 12, 2028. Includes a 1-day safety buffer. This is a recommendation, not a guranteed deadline.\nAI-reported notice: 24 hours before renewal. Not a verified deadline."
}

7.
{
"service_name":"Super Duolingo"
"record_type":"subscription"
"amount_cents":8399
"currency":"USD"
"frequency":"Yearly"
"renewal_date":"2028-03-05"
"trial_end_date":NULL
"cancellation_deadline":"2028-02-26"
"cancellation_instructions":"Turn off automatic renewal at least one week before renewal."
"notes":"Recommended cancellation date: February 26, 2028. Includes a 1-day safety buffer. This is a recommendation, not a guranteed deadline.\nAI-reported notice: 1 weeks before renewal. Not a verified deadline."
}

8.
{
"service_name":"Disney+"
"record_type":"subscription"
"amount_cents":1599
"currency":"USD"
"frequency":"Monthly"
"renewal_date":"2028-04-12"
"trial_end_date":NULL
"cancellation_deadline":NULL
"cancellation_instructions":"Disable recurring billing before the membership renews."
"notes":"Could not calculate a recommended cancellation date: Cancellation notice is unknown, review the policy."
}

9.
{
"service_name":"Adobe Creative Cloud"
"record_type":"subscription"
"amount_cents":5999
"currency":"USD"
"frequency":"Monthly"
"renewal_date":"2028-05-09"
"trial_end_date":NULL
"cancellation_deadline":"2028-05-05"
"cancellation_instructions":"Submit a cancellation request at least 72 hours before renewal."
"notes":"Recommended cancellation date: May 05, 2028. Includes a 1-day safety buffer. This is a recommendation, not a guranteed deadline.\nAI-reported notice: 72 hours before renewal. Not a verified deadline."
}

10.
{
"service_name":"Headspace"
"record_type":"subscription"
"amount_cents":6999
"currency":"USD"
"frequency":"Yearly"
"renewal_date":"2028-06-01"
"trial_end_date":NULL
"cancellation_deadline":NULL
"cancellation_instructions":"Cancel prior to the renewal date to avoid another paid period."
"notes":"Could not calculate a recommended cancellation date: Cancellation notice is unknown, review the policy."
}

11.
{
"service_name":"YouTube Premium"
"record_type":"subscription"
"amount_cents":1399
"currency":"USD"
"frequency":"Monthly"
"renewal_date":"2028-07-18"
"trial_end_date":NULL
"cancellation_deadline":"2028-07-15"
"cancellation_instructions":"Cancel no less than 48 hours before the payment is processed."
"notes":"Recommended cancellation date: July 15, 2028. Includes a 1-day safety buffer. This is a recommendation, not a guranteed deadline.\nAI-reported notice: 48 hours before renewal. Not a verified deadline."
}

12.
{
"service_name":"MasterClass"
"record_type":"subscription"
"amount_cents":12000
"currency":"USD"
"frequency":"Yearly"
"renewal_date":"2028-08-30"
"trial_end_date":NULL
"cancellation_deadline":"2028-08-15"
"cancellation_instructions":"Cancel at least two weeks before the renewal date."
"notes":"Recommended cancellation date: August 15, 2028. Includes a 1-day safety buffer. This is a recommendation, not a guranteed deadline.\nAI-reported notice: 2 weeks before renewal. Not a verified deadline."
}

13.
{
"service_name":"Paramount+ Premium"
"record_type":"subscription"
"amount_cents":1299
"currency":"USD"
"frequency":"Monthly"
"renewal_date":"2028-09-17"
"trial_end_date":NULL
"cancellation_deadline":"2028-09-14"
"cancellation_instructions":"Cancel at least 48 hours before renewal to avoid another paid period."
"notes":"Recommended cancellation date: September 14, 2028. Includes a 1-day safety buffer. This is a recommendation, not a guranteed deadline.\nAI-reported notice: 48 hours before renewal. Not a verified deadline."
}

14.
{
"service_name":"Notion Plus"
"record_type":"subscription"
"amount_cents":1000
"currency":"USD"
"frequency":"Monthly"
"renewal_date":"2028-10-12"
"trial_end_date":NULL
"cancellation_deadline":NULL
"cancellation_instructions":"Turn off automatic renewal before the next billing cycle begins."
"notes":"Could not calculate a recommended cancellation date: Cancellation notice is unknown, review the policy."
}

15.
{
"service_name":"Grammarly Pro"
"record_type":"subscription"
"amount_cents":3000
"currency":"USD"
"frequency":"Monthly"
"renewal_date":"2028-11-04"
"trial_end_date":NULL
"cancellation_deadline":"2028-10-31"
"cancellation_instructions":"Cancel at least 3 days before renewal."
"notes":"Recommended cancellation date: October 31, 2028. Includes a 1-day safety buffer. This is a recommendation, not a guranteed deadline.\nAI-reported notice: 3 days before renewal. Not a verified deadline."
}

16.
{
"service_name":"Microsoft 365 Personal"
"record_type":"subscription"
"amount_cents":9999
"currency":"USD"
"frequency":"Yearly"
"renewal_date":"2028-12-28"
"trial_end_date":NULL
"cancellation_deadline":"2028-12-22"
"cancellation_instructions":"Turn off recurring billing at least five days before renewal."
"notes":"Recommended cancellation date: December 22, 2028. Includes a 1-day safety buffer. This is a recommendation, not a guranteed deadline.\nAI-reported notice: 5 days before renewal. Not a verified deadline."
}

17.
{
"service_name":"LinkedIn Premium Career"
"record_type":"subscription"
"amount_cents":3999
"currency":"USD"
"frequency":"Monthly"
"renewal_date":"2029-01-05"
"trial_end_date":NULL
"cancellation_deadline":"2029-01-02"
"cancellation_instructions":"Cancel two days before the trial expires to avoid another paid period."
"notes":"Recommended cancellation date: January 02, 2029. Includes a 1-day safety buffer. This is a recommendation, not a guranteed deadline.\nAI-reported notice: 2 days before renewal. Not a verified deadline."
}

18.
{
"service_name":"Walmart+"
"record_type":"subscription"
"amount_cents":9800
"currency":"USD"
"frequency":"Yearly"
"renewal_date":"2029-02-28"
"trial_end_date":NULL
"cancellation_deadline":NULL
"cancellation_instructions":"May cancel at any point before renewal."
"notes":"Could not calculate a recommended cancellation date: Cancellation notice is unknown, review the policy."
}

19.
{
"service_name":"Crunchyroll Mega Fan"
"record_type":"subscription"
"amount_cents":1199
"currency":"USD"
"frequency":"Monthly"
"renewal_date":"2029-03-23"
"trial_end_date":NULL
"cancellation_deadline":"2029-03-19"
"cancellation_instructions":"Submit cancellation at least 72 hours before renewal."
"notes":"Recommended cancellation date: March 19, 2029. Includes a 1-day safety buffer. This is a recommendation, not a guranteed deadline.\nAI-reported notice: 72 hours before renewal. Not a verified deadline."
}

20.
{
"service_name":"Squarespace Personal"
"record_type":"subscription"
"amount_cents":19200
"currency":"USD"
"frequency":"Yearly"
"renewal_date":"2029-04-30"
"trial_end_date":NULL
"cancellation_deadline":"2029-04-22"
"cancellation_instructions":"Cancel at least seven days before renewal to avoid another paid period."
"notes":"Recommended cancellation date: April 22, 2029. Includes a 1-day safety buffer. This is a recommendation, not a guranteed deadline.\nAI-reported notice: 7 days before renewal. Not a verified deadline."
}
## Extracted Subscription Information before Data Validation
1.
{
    "name": "Target Circle 360",
    "price": 49,
    "billing_cycle": "yearly",
    "renewal_date": "September 02, 2027",
    "cancellation_policy": "Cancel any time before the renewal date to avoid another paid period.",
    "cancellation_notice_amount": null,
    "cancellation_notice_unit": null
}

2.
{
    "name": "Spotify Premium",
    "price": 14.99,
    "billing_cycle": "monthly",
    "renewal_date": "October 20, 2027",
    "cancellation_policy": "Cancel at least 48 hours before the upcoming renewal.",
    "cancellation_notice_amount": 48,
    "cancellation_notice_unit": "hours"
}

3.
{
    "name": "Netflix Standard",
    "price": 17.99,
    "billing_cycle": "monthly",
    "renewal_date": "November 15, 2027",
    "cancellation_policy": "End your membership before the next payment is processed.",
    "cancellation_notice_amount": null,
    "cancellation_notice_unit": null
}

4.
{
    "name": "Canva Pro",
    "price": 119.99,
    "billing_cycle": "yearly",
    "renewal_date": "December 10, 2027",
    "cancellation_policy": "Cancel no later than 3 days before the scheduled renewal to avoid another paid period.",
    "cancellation_notice_amount": 3,
    "cancellation_notice_unit": "days"
}

5.
{
    "name": "Hulu",
    "price": 9.99,
    "billing_cycle": "monthly",
    "renewal_date": "January 08, 2028",
    "cancellation_policy": "Cancel before the trial ends to avoid another paid period.",
    "cancellation_notice_amount": null,
    "cancellation_notice_unit": null
}

6.
{
    "name": "Audible Premium Plus",
    "price": 14.95,
    "billing_cycle": "monthly",
    "renewal_date": "February 14, 2028",
    "cancellation_policy": "Cancel at least 24 hours before the trial expires to avoid another paid period.",
    "cancellation_notice_amount": 24,
    "cancellation_notice_unit": "hours"
}

7.
{
    "name": "Super Duolingo",
    "price": 83.99,
    "billing_cycle": "yearly",
    "renewal_date": "March 5, 2028",
    "cancellation_policy": "Turn off automatic renewal at least one week before renewal.",
    "cancellation_notice_amount": 1,
    "cancellation_notice_unit": "weeks"
}

8.
{
    "name": "Disney+",
    "price": 15.99,
    "billing_cycle": "monthly",
    "renewal_date": "April 12, 2028",
    "cancellation_policy": "Disable recurring billing before the membership renews.",
    "cancellation_notice_amount": null,
    "cancellation_notice_unit": null
}

9.
{
    "name": "Adobe Creative Cloud",
    "price": 59.99,
    "billing_cycle": "monthly",
    "renewal_date": "May 09, 2028",
    "cancellation_policy": "Submit a cancellation request at least 72 hours before renewal.",
    "cancellation_notice_amount": 72,
    "cancellation_notice_unit": "hours"
}

10.
{
    "name": "Headspace",
    "price": 69.99,
    "billing_cycle": "yearly",
    "renewal_date": "June 01, 2028",
    "cancellation_policy": "Cancel prior to the renewal date to avoid another paid period.",
    "cancellation_notice_amount": null,
    "cancellation_notice_unit": null
}

11.
{
    "name": "YouTube Premium",
    "price": 13.99,
    "billing_cycle": "monthly",
    "renewal_date": "July 18, 2028",
    "cancellation_policy": "Cancel at least 48 hours before payment is processed to avoid another paid period.",
    "cancellation_notice_amount": 48,
    "cancellation_notice_unit": "hours"
}

12.
{
    "name": "MasterClass",
    "price": 120,
    "billing_cycle": "yearly",
    "renewal_date": "August 30, 2028",
    "cancellation_policy": "Cancel at least two weeks before the renewal date to avoid another paid period.",
    "cancellation_notice_amount": 2,
    "cancellation_notice_unit": "weeks"
}

13.
{
    "name": "Paramount+ Premium",
    "price": 12.99,
    "billing_cycle": "monthly",
    "renewal_date": "September 17, 2028",
    "cancellation_policy": "Cancel at least 48 hours before renewal.",
    "cancellation_notice_amount": 48,
    "cancellation_notice_unit": "hours"
}

14.
{
    "name": "Notion Plus",
    "price": 10,
    "billing_cycle": "monthly",
    "renewal_date": "October 12, 2028",
    "cancellation_policy": "Turn off automatic renewal before the next billing cycle begins.",
    "cancellation_notice_amount": null,
    "cancellation_notice_unit": null
}

15.
{
    "name": "Grammarly Pro",
    "price": 30,
    "billing_cycle": "monthly",
    "renewal_date": "November 04, 2028",
    "cancellation_policy": "Cancel at least 3 days before renewal.",
    "cancellation_notice_amount": 3,
    "cancellation_notice_unit": "days"
}

16.
{
    "name": "Microsoft 365 Personal",
    "price": 99.99,
    "billing_cycle": "yearly",
    "renewal_date": "December 28, 2028",
    "cancellation_policy": "Turn off recurring billing at least five days before renewal.",
    "cancellation_notice_amount": 5,
    "cancellation_notice_unit": "days"
}

17.
{
    "name": "LinkedIn Premium Career",
    "price": 39.99,
    "billing_cycle": "monthly",
    "renewal_date": "January 05, 2029",
    "cancellation_policy": "Cancel two days before the trial expires to avoid another paid period.",
    "cancellation_notice_amount": 2,
    "cancellation_notice_unit": "days"
}

18.
{
    "name": "Walmart+",
    "price": 98,
    "billing_cycle": "yearly",
    "renewal_date": "February 28, 2029",
    "cancellation_policy": "Cancel at any point before renewal to avoid another paid period.",
    "cancellation_notice_amount": null,
    "cancellation_notice_unit": null
}

19.
{
    "name": "Crunchyroll Mega Fan",
    "price": 11.99,
    "billing_cycle": "monthly",
    "renewal_date": "March 23, 2029",
    "cancellation_policy": "Cancel at least 72 hours before renewal.",
    "cancellation_notice_amount": 72,
    "cancellation_notice_unit": "hours"
}

20.
{
    "name": "Squarespace Personal",
    "price": 192,
    "billing_cycle": "yearly",
    "renewal_date": "April 30, 2029",
    "cancellation_policy": "Cancel at least seven days before renewal.",
    "cancellation_notice_amount": 7,
    "cancellation_notice_unit": "days"
}
