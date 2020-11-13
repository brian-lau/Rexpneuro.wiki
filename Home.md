just a reminder:

test <- dat$trial_data %>% nest_join(dat$tracker_data, name = "tracker")

ggplot(test[6,]$tracker[[1]], aes(t,pressure)) + geom_line()

processing nested tibbles

temp %>% mutate(x = map_dbl(tracker, function(df) mean(df$pressure)))

https://cran.r-project.org/web/packages/tidyr/vignettes/nest.html