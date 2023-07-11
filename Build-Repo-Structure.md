This way we can maintain the structure of having one build repo for dev and another for prod serving everything from Github or a single azure site. In theory if we wanted to combine everything into a solids-build and solids-build-prod repo

* release-16.0.0-alpha.6
* release-16.0.0-alpha.7
* ...

solids-build (aggregate managed plugins into single dev and prod build repos)

* amcharts5
  * release-16.0.0-alpha.6
  * release-16.0.0-alpha.7
  * ...
* owl-carousel
  * release-16.0.0-alpha.6
  * release-16.0.0-alpha.7
  * ...