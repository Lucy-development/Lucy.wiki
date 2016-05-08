We used Load Impact for performance testing. The test lasted 5 minutes, during which 50 virtual users accessing Lucy's login and main page were simulated. The users made requests to the website every 10 seconds, the script can be seen [here](https://github.com/PriitPaluoja/Lucy/blob/master/loadimpact_script).

### Chart
![Load Impact Chart](https://github.com/PriitPaluoja/Lucy/blob/master/loadimpact_chart.png)

### URLs
![Load Impact Pages](https://github.com/PriitPaluoja/Lucy/blob/master/loadimpact_pages.png)

The results show that when increasing the number of users, the load time stays on the same level, about 200 ms, which indicates a successful performance. As optimization was done before load tests, this result was expected.
