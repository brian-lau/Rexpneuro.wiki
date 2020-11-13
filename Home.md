just a reminder:

test <- dat$trial_data %>% nest_join(dat$tracker_data, name = "tracker")
ggplot(test[6,]$tracker[[1]], aes(t,pressure)) + geom_line()