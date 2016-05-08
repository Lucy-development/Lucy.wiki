We used Load Impact ([loadimpact.com](https://loadimpact.com/)) for performance testing. The test lasted 5 minutes, during which 50 simulated virtual users made requests to the website every 10 seconds. 
The script for the user scenario used in the tests can be seen [here](https://github.com/PriitPaluoja/Lucy/blob/master/loadimpact_script).

### Chart
The extremely long load time for the first user is due to the fact that the dyno has not started yet. 
![Load Impact Chart](https://github.com/PriitPaluoja/Lucy/blob/master/loadimpact_chart.png)

### URLs
![Load Impact Pages](https://github.com/PriitPaluoja/Lucy/blob/master/loadimpact_pages.png)

The results show that when increasing the number of users, the load time stays on the same level, about 200 ms, which indicates a successful performance. As optimization was done before load tests, this result was expected.
