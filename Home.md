cribbage-play-random-statistics is a research and development tool to be used as a part of my overall [vision](https://www.atlassian.com/blog/agile/getting-roadmap-right-tips-and-tricks-from-our-planning-experts) of creating a software product which plays, analyzes and assists humans in the play, practice and analysis of cribbage games with any number of players provably better than any human is known to be able to play or analyze cribbage.  The target group of users or personas of this vision is:
* cribbage play researchers (user interested in making and sharing via published documents and/or working software new discoveries about skillful cribbage play),
* cribbage play analysts (user interested in deeply and scientifically analyzing the play of cribbage games),
* cribbage play practicers (user interested in increasing their cribbage play skill level through game and game element practice) and
* striving cribbage players (user interested in playing cribbage games against high level opponents).

The product [Hero metric](https://www.atlassian.com/blog/agile/getting-roadmap-right-tips-and-tricks-from-our-planning-experts) is statistical confidence level that the product's taken or suggested play actions result in or would result in wins in more than 50% of complete games played against the N-1 statistically best, non-collaborating living human N-player cribbage players for all N between 2 and 11, inclusive.

Product sub-metric 1 is statistical confidence level that the product's taken or suggested play actions during the play phase of the first hand of two-player cribbage games with random discard to crib score more points for the product than for available product testers.  I chose this as an initial metric as I should be able to improve on this metric in the next few months, a reasonable planning timeframe.

Product development theme 1 is two-player first hand with random discard to crib cribbage play phase algorithm improvement, the most direct way in which to improve product sub-metric 1.  This will be done alternately via two product features:
1) statistically analyzed hand 1 product self-play with different play phase algorithms and
2) statistically analyzed hand 1 human play versus the product's best play phase algorithms.
The set of [epics and stories](https://www.atlassian.com/agile/agile-roadmap) required to implement the two above features is not yet clear, will span multiple one-week development sprints, but should not span a double-digit number of sprints.

The establishment of a baseline or control measurement against which to measure algorithmic improvements seems like a good first story, and should be achievable within a single or at most two one-week development sprints.  That first story, worded as a [SMART/INVEST](http://xp123.com/articles/invest-in-good-stories-and-smart-tasks/) Agile story has been recorded as [project issue #1](https://github.com/markafitzgerald1/cribbage-play-random-statistics/issues/1).