##User Interface##
* Users must be allowed to set default height for each graph
* Should be a dashboard that shows all metrics which are currently deviating from their normal range
* Should be able to take two metrics and graph calculation based on their values e.g. graph crashes/sessions. (calculated at graph time or new derived metric created, backpopulated, and recorded moving forward?)
* Should ask admins about recent metric deviations to confirm whether or not it was an issue or rely on admins to record issues.
* When an issue happens, admins should be able to annotate it explaining what the root cause was, how it was resolved, and what the impact was and provide a ticket number. When the data shows similar behavior, users can see the details from those past events.

##System##
* It must be able to identify long term trends such as a specific machine having more errors/issues than other machines or an entire colo or some other group is performing worse.
* It must be able to identify groups impacted by real-time issues. For example, out of 4 colos, impact is localized to 1. It can do this by pivoting on most of the possible columns such as workgroup, staffgroup, vendor, location, etc
* Alerts should allow users to specify which pivots they always want to see regardless of whether or not it shows isolated impact. For example, one vendor is having issue, but alert still shows count of impacted users by workgroup.
* Every type of data must be compared to every other type of data and their correlation coefficient score recorded. This should find correlations regardless of whether one dips when the other spikes or if one has small spikes when the other has large spikes.
* Every type of data must be compared with every other type of data specifically when there are major deviations. Data might normally have low correlation, but when one has a major deviation, the other deviates as well.
* Every type of data must be compared to its own historical data to find YoY, MoM, WoW, DoD, HoH, etc trends
* When data types are linked by normal correlation, deviation correlation, etc admins must be able to select the direction of dependency. For example, when the network performance dips and Siebel performance dips and they are linked, the link can specify that Siebel depends on the network.
* Data type links must be able to be manually created. If data isn't linked through correlation, admins can manually label dependencies.
* Alerts should list dependencies as possible impact. For example, network performance alert lists CS Tools as possibly being impacted.
* Must be scalable across many machines
* System should have different machines for UI, data processing, database, data collectors, etc as needed
* Systems should be able to feed data via locally installed application, web service, direct inserts, remote pull etc
* System must require login with user roles that limit access
* System must be able to intake aggregates such as select count(*) from dual or raw data which is aggregated after. 
* Should be able to take in things such as exceptions and find patterns. 
* System must not depend on copying all data from the source. Can pull aggregates from source or even graph/analyze directly from the source.


##Optional##
* Could use Docker containers
* Could be auto scaling with NGINX
* Could use Python, R, Java, C#, JSNode, etc for UI, web service, ui, etc. Languages should be researched to find best