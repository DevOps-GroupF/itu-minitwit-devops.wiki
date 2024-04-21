1. configured filebeat.yml to match index patterns: 
	filebeat-elastic-* for kibana/elasticsearch logs
	filebeat-minitwit-* for all of your Minitwit looging.
	filebeat-ngix-*
2. Implemented dotnet Serilog
3. Login to kibana: http://localhost:5601 with user elastic and password from the .env file
4. Click on stack management
5. click on index management
6. click on .monitoring-beats-7-2024.04.06 
7. click on Discover index
8. click on .monitoring-beats-7-2024.04.06 in upper left corner and click on create a data view