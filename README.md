# Solar-PV-rooftop-solar-impacted-Massachusetts-electricity-consumption-from-the-grid
Solar panels on roofs, also known as behind-the-meter (BTM) solar, have really changed how folks in Massachusetts get their electricity from the grid over the last ten years, especially by cutting down how much power they need to buy during the day. This shift is awesome for a greener future, but it also means the folks managing our power grid have to be super smart about making sure everything stays stable. It's like a balancing act!

Here's what we're looking at:

How has rooftop solar changed how much electricity Massachusetts gets from the main power grid?

What does this mean for the state's energy mix down the road?

And how does it affect the stability of our electricity grid?


SELECT 
  Year,
  Month,
  SUM(CASE WHEN Sector IN ('Residental', 'Commercial') THEN `Solar Energy` ELSE 0 END) AS BTM_Solar_Consumption_Trillion_BT,
  SUM(`Total Renewable Energy`) AS Total_Renewable_Energy_Trillion_BTU,
  (SUM(CASE WHEN Sector IN('Residental', 'Commercial') THEN `Solar Energy` ELSE 0 END) * 100.0) /
 NULLIF(SUM(`Total REnewable Energy`), 0) AS BTM_Solar_Percentage_of_Total_Renewable  
 FROM `name-project-432619.Dataset_ID.Solar-PV-rooftop-solar-impacted-Massachusetts-electricity-consumption-from-the-grid`
 WHERE Year BETWEEN 2015 AND 2024
GROUP BY Year, Month
ORDER BY Year, Month
LIMIT 1000
