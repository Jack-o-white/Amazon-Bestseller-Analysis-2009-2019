An analysis of the top 50 bestsellers on Amazon between 2009 and 2019 using Pandas and Matplotlib.
The plot below shows average rating per year across both fiction and non fiction:

<img width="400" height="270" alt="Avg rating per year all" src="https://github.com/user-attachments/assets/fd55078f-48e6-4c19-8c49-ce6f0ff1ed08" />

I found that average rating across fiction and non fiction had increased by 15.6% from 2009 to 2019. I decided to look at fiction and non fiction separately to compare their trends:

<img width="400" height="270" alt="Avg ratings per year for f vs nf" src="https://github.com/user-attachments/assets/fd82b8eb-74d9-4333-822a-da2aee3bae0c" />

The average ratings for fiction and non fiction both increased from 2009-2019, but non fiction was consistently rated lower than fiction, except for 2012 where fiction had its lowest-rated year.
I then plotted average number of reviews to determine whether more recent publications were rated more highly due to recency bias, but with fewer reviews than older publications which would skew the average:

<img width="400" height="270" alt="Avg reviews per year for f vs nf" src="https://github.com/user-attachments/assets/6af142e3-42b2-4ebd-bedb-b64c94b99c26" />

Interestingly, both the average number of reviews and average ratings increased with time, which is unexpected as books published in 2009 should have amassed more reviews than those published in 2019.
I expect this is most likely due to the rising popularity and use of Amazon, and the result of Amazon prompting users to review books more frequently.

Note:
I plotted the average rating graphs beginning at 4 (out of 5) as this is an analysis of the averages, however the lowest rated book was 3.3/5.
