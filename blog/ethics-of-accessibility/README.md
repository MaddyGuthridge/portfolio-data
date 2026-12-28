# The ethics of accessibility; in games as in real life

Gaming is, for the most part, a medium where huge amounts of effort are put into accessibility. Compared to other forms of digital entertainment, it requires comparatively little ongoing cost, and despite the complexities of designing highly-interactive media, many steps have been taken to make these experiences accessible to an enormous range of people, through translations, dynamic subtitles, high-visibility colour filters or rendering pipelines, and even fully-modular game controllers such as the Xbox Adaptive Controller[^1]. It is also a medium that benefits hugely from the "[curb cut effect](https://en.wikipedia.org/wiki/Curb_cut_effect)", where accessibility options bring benefit to other users as well. Captions allow players to enjoy games in environments where they can't rely on audio cues, and screen-shake and controller vibration settings are frequently used by top-level players to gain an ounce of added precision.

[^1]: While Xbox is generally considered to be a trailblazer in terms of developing accessible technologies for gaming, it is important to keep in mind the unfathomable awfulness of Microsoft's other business ventures.

However, the industry and community around it isn't perfect, and some recent decisions and discourse have convinced me that we still have a very long way to go before gaming is truly equitable. This is due to a combination of game design challenges and community sentiment, both of which become particularly difficult when games get competitive. In this essay, we shall examine a notoriously inaccessible game mechanic in the game Splatoon 3, discussing the problems it poses and analysing its impact throughout the community, before exploring the parallels with other "real-life" accessibility issues.

## Splatoon and Splattercolor Screen

Splatoon is a team-based competitive "shooter" where teams of 4 fight for control over the map or an objective. Players make use of a combination of a main weapon, a secondary "sub" weapon, and an ultimate "special" ability. The widely-varied gameplay and inputs mean that players can choose from an enormous number of "kit" combinations.

However, some kits are less accessible than others. For example, the "inkbrush" weapon requires rapidly tapping the right trigger, which is simply impossible for many people to do at the optimal pace of ten times per second. While some game controllers do offer a "rapid-fire macro", these kinds of assistive tools are usually banned in competitive play. While this isn't ideal, the negative impact is at least minimised by the small number of weapons that require this kind of rapid input, with only 4 of the 173 weapon kits demanding such rapid-fire inputs. Affected players can still have a great time by playing on any of those other weapons.

However, these issues become a much larger problem when the accessibility issues are caused by the impacts of weapons and abilities used by other players. The biggest example of this is the special weapon "Splattercolor Screen", which produces an enormous opaque screen that slowly moves across the map. Enemy players who are hit by the screen have their display turn greyscale, and hear loud static noises for the next six seconds. This can trigger significant problems for photosensitive people, and the sounds and visuals are reported to cause migraines for others. According to [an IGN article](https://www.ign.com/articles/splatoon-3s-newest-weapon-is-actively-hurting-the-disabled-community) from shortly after the special's release, it even caused seizures. One user I spoke to described the sound as "like fingernails on a chalkboard", and one of my friends has to recover for several hours whenever she is hit by it. I personally find the sound to be disproportionately disorienting, to the point where being hit can make me entirely useless for the duration of the effect, especially on days where I am tired or overwhelmed. While Nintendo did release a patch that decreases the risk to photosensitive people, this did not fully fix the visual impacts and did not do anything to address the auditory impacts.

The problem here is specifically that this special is designed to be disorienting and distracting to your opponents, and optimal usage of it means that players either have very little ability to avoid the negative effects, or are forced to play suboptimally by rerouting their movement to avoid it. I do appreciate the concept of a special that causes disorientation from a game design perspective, but the fact of that matter is that this design disproportionately impacts disabled and neurodiverse people in a way that does not seem in-line with Splatoon's generally inclusive nature.

I spoke to [Radha](https://bsky.app/profile/ismiseradha.bsky.social), one of the creators of the Splatoon Community Census, who shared relevant questions from the 2026 survey responses with me for analysis. While the nearly 2973 responses does not cover the full breadth of the community, especially in non-English-speaking areas, it still covers a substantial portion of the active English-speaking competitive playerbase. Analysis of this data yielded many extremely interesting insights.

According to this survey, almost 30% of respondents are sensitive to Screen in some way. The majority of the affected players do report "only a little" sensitivity, which could be an acceptable level of sensitivity for a special that is designed to be disorienting and disruptive. Due to the design of the survey question, it is difficult to determine whether this reported sensitivity caused discomfort for those players, but I personally consider "mild" and "significant" impact to be an unacceptable level of impact. Furthermore, the impact is even greater on neurodivergent and disabled players, with 39% and 46% reporting sensitivity to Screen respectively[^2].


![[screen_sensitivity_breakdown.png|A set of pie charts breaking down the impact of Splattercolor Screen for the general playerbase]]

<details>
<summary>Click for a detailed breakdown of the chart info</summary>

<em>Are you sensitive to the visual or audio effects of Splattercolor Screen?</em>

<table>
  <thead>
    <tr>
      <th></th>
      <th scope="col">
        No
      </th>
      <th scope="col">
        Yes, but only a little
      </th>
      <th scope="col">
        Yes, it impacts me mildly
      </th>
      <th scope="col">
        Yes, it significantly impacts me
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">
        All respondents
      </th>
      <td>
        72.1%
      </td>
      <td>
        17.0%
      </td>
      <td>
        8.2%
      </td>
      <td>
        2.7%
      </td>
    </tr>
    <tr>
      <th scope="row">
        Neurodiverse players
      </th>
      <td>
        61.0%
      </td>
      <td>
        22.5%
      </td>
      <td>
        12.1%
      </td>
      <td>
        4.4%
      </td>
    </tr>
    <tr>
      <th scope="row">
        Disabled players
      </th>
      <td>
        54.3%
      </td>
      <td>
        24.0%
      </td>
      <td>
        15.6%
      </td>
      <td>
        6.0%
      </td>
    </tr>
  </tbody>
</table>
</details>

[^2]: It should be noted that a lot of neurodivergent people see their conditions as both neurodivergence and as a disability. I personally subscribe to this perspective on my own condition. However, the community census asks about disability and neurodiversity separately. A lot of neurodiverse people commented that they were unsure how to answer about disability because of the neurodiversity question, and so I decided to count them separately, as I believed this would give more-accurate insights based on the way that respondents chose to answer the questions.

While this chart specifically considers self-identification of disability, I believe that it is important to consider a [social model of disability](https://en.wikipedia.org/wiki/Social_model_of_disability), in which an impairment is distinct from the corresponding disability, and where a disability is instead a failure of society to accommodate that person's needs. For much of the remainder of this essay, I shall describe players who are sensitive to Screen as "disabled" because the usage of Screen in Splatoon fails to accommodate their accessibility needs. However, this does not necessarily indicate that those people are disabled outside of Splatoon, and I do not wish to thrust that label upon them outside this specific context. People should be free to self-identify with terms that describe them best.

In addition, there is some level of correlation between player's sensitivity to Screen and their reported rating in "X Battles", the game's ranking system for highest-level players. Players who report greater sensitivity to screen tend to have a lower X Rank Power, which may be indicative of these players facing undue struggle due to the impact of the special[^3].

![[xrank_vs_screen_sensitivity.png|A box plot, showing the relationship between screen sensitivity and X Rank power]]

<details>
<summary>Click for a detailed breakdown of the chart info</summary>

<em>X Rank Power by Splattercolor Screen Sensitivity</em>

<table>
  <thead>
    <tr>
      <th></th>
      <th scope="col">
        Not sensitive
      </th>
      <th scope="col">
        Yes, but only a little
      </th>
      <th scope="col">
        Yes, it impacts me mildly
      </th>
      <th scope="col">
        Yes, it significantly impacts me
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">
        Sample size
      </th>
      <td>
        1253
      </td>
      <td>
        312
      </td>
      <td>
        166
      </td>
      <td>
        54
      </td>
    </tr>
    <tr>
      <th scope="row">
        Lowest non-outlier
      </th>
      <td>
        1200.0
      </td>
      <td>
        1300.0
      </td>
      <td>
        1200.0
      </td>
      <td>
        1500.0
      </td>
    </tr>
    <tr>
      <th scope="row">
        25th percentile
      </th>
      <td>
        1949.7
      </td>
      <td>
        1958.0
      </td>
      <td>
        1900.0
      </td>
      <td>
        1877.0
      </td>
    </tr>
    <tr>
      <th scope="row">
        Median
      </th>
      <td>
        2200.0
      </td>
      <td>
        2167.1
      </td>
      <td>
        2125.4
      </td>
      <td>
        2100.0
      </td>
    </tr>
    <tr>
      <th scope="row">
        75th percential
      </th>
      <td>
        2459.8
      </td>
      <td>
        2450.0
      </td>
      <td>
        2402.2
      </td>
      <td>
        2345.5
      </td>
    </tr>
    <tr>
      <th scope="row">
        Highest non-outlier
      </th>
      <td>
        3201.9
      </td>
      <td>
        3143.0
      </td>
      <td>
        3139.9
      </td>
      <td>
        2950.0
      </td>
    </tr>
  </tbody>
</table>
</details>

[^3]:
    Some may hypothesise that players who are adversely affected by Screen are inherently worse at Splatoon for unrelated reasons. To investigate this, I compared plots of X Rank power (where Screen cannot be banned) against LUTI division (where Screen can be banned), finding a similar spread in LUTI division at all levels aside from the very highest levels. However, due to the comparatively minuscule fraction of players with a reported LUTI division who are impacted by Screen, the lack of highest-level players is likely a result of a small sample size. As such, I am not compelled this theory. In addition, I wish to proactively express my distaste towards proponents of theories like this. Claims that disabled people are inherently worse than their fully-abled peers are often used disingenuously to advocate against disability inclusion in a way that fragments us and fights against the diversity that is widely-regarded to be the Splatoon community's greatest strength.
    ![[luti_vs_screen_sensitivity.png|A violin plot showing LUTI division in comparison with Screen sensitivity]]

    <details>
    <summary>Click for a detailed breakdown of the chart info</summary>

    <em>LUTI Division by Splattercolor Screen Sensitivity</em>

    <table>
      <thead>
        <tr>
          <th></th>
          <th scope="col">
            Not sensitive
          </th>
          <th scope="col">
            Yes, but only a little
          </th>
          <th scope="col">
            Yes, it impacts me mildly
          </th>
          <th scope="col">
            Yes, it significantly impacts me
          </th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <th scope="row">
            Sample size
          </th>
          <td>
            429
          </td>
          <td>
            129
          </td>
          <td>
            66
          </td>
          <td>
            33
          </td>
        </tr>
        <tr>
          <th scope="row">
            Lowest division
          </th>
          <td>
            10
          </td>
          <td>
            10
          </td>
          <td>
            10
          </td>
          <td>
            10
          </td>
        </tr>
        <tr>
          <th scope="row">
            25th percentile
          </th>
          <td>
            9
          </td>
          <td>
            9
          </td>
          <td>
            9
          </td>
          <td>
            9
          </td>
        </tr>
        <tr>
          <th scope="row">
            Median
          </th>
          <td>
            7
          </td>
          <td>
            7
          </td>
          <td>
            7
          </td>
          <td>
            7
          </td>
        </tr>
        <tr>
          <th scope="row">
            75th percential
          </th>
          <td>
            4
          </td>
          <td>
            4
          </td>
          <td>
            5
          </td>
          <td>
            5
          </td>
        </tr>
        <tr>
          <th scope="row">
            Highest division
          </th>
          <td>
            X
          </td>
          <td>
            X
          </td>
          <td>
            1
          </td>
          <td>
            1
          </td>
        </tr>
      </tbody>
    </table>
    </details>

Fortunately, despite the numerous issues, the overall impacts of this special overall were minimal because it was extremely underpowered, and so beyond the initial novelty when it was introduced, playing against a player using it was comparatively rare due to the uselessness of the special in the metagame -- the set of tactics and gameplay approaches considered to be optimal by the community.

## Sendou and the Screen ban

And now to introduce another aspect of competitive Splatoon: *Sendou.ink*. It is the main competitive hub for Splatoon, where tournaments and other events are organised. In response to the introduction of the Splattercolor Screen, they introduced a toggle allowing players to ban it for all Sendou-managed games. If any player had requested to ban it in a Sendou-managed game, then all players within that game would be forbidden from using weapon kits with Screen. While this ban did not apply to non-competitive Splatoon games, it did give impacted community members some much-needed reprieve from the accessibility impacts of the special in competitive play.

Of particular note, I want to draw attention to some of the key aspects of this implementation that made it a good option for helping players to ensure their accessibility needs were met:

- Opting into the ban was quick, easy, and permanent, meaning that users who may struggle with executive function did not need to work through a laborious process repeatedly.
- The ban was applied by default for all Sendou matches that player participates in, meaning that no further interaction was required, and the impacted player could simply focus on enjoying the game without stressing about risks of harm towards them.
- The ban was anonymous, so while other players could see that Screen was banned for a particular match, they were not given any information on which player(s) in particular were impacted, meaning that there was far less risk of someone's disability status being outed.

However, the option wasn't perfect. It does not (in my opinion) sufficiently explain the reasons for its existence, or its behaviour.

![[sendou_ban_old.png|A screenshot of the old option for banning Screen on Sendou. It includes a toggle switch labelled "Accessibility: Avoid Splattercolor Screen. Affects tournaments, scrims and SendouQ"]]

I contacted Sendou, the site's creator and namesake, asking for statistics on how users and tournaments interact with the Screen banning system. He shared that of the 7714 players who participated in a tournament in the last 12 months, 14.4% had configured the Screen ban on their account. Tournaments could also be configured to ignore player preferences for Screen ban. If that option was set, then Screen would be permitted in all games within that tournament. Thankfully, only 5.5% of tournaments in 2026 made use of this option.

For about 3 years, this arrangement was accepted by the competitive community without issue. But all of this changed in November of 2026, when Nintendo released version 12.0.0 of Splatoon 3.

## Uh oh! Splattercolor Screen is competitively viable now

When [version 12 of Splatoon 3](https://splatoonwiki.org/wiki/Version_12.0.0_\(Splatoon_3\)) released, it tripled the area control power of the Splattercolor Screen. All of a sudden, the special went from entirely unviable to offering some of the best area control in the entire game. In response, usage of the special has jumped enormously, with weapon kits using the special being extremely prominent in the "Sendouq Season 13 Finale" tournament which happened soon after the ban. There is some debate as to whether this enormous usage spike is actually reflective of the level of power the special has, or whether it is just from players experimenting with the "shiny new revamp". At the very least, the general consensus is that even if it is not "top tier", Screen is at least a reasonable choice in some situations.

Given the newfound competitive viability of Screen, debate has once again arisen on the ethics of allowing users to ban it.

***IMPORTANT:*** *In the following sections, I shall be sharing quotes from community leaders and anonymised members of the Splatoon community to showcase various perspectives on the matter. I implore you not to attempt to find or harass any of these individuals, regardless of your opinions on their perspectives.*

### The diversity of the metagame

A common opinion voiced in this discourse is that people should be able to play the game in the way that they believe is best, because despite the accessibility impact, sacrificing the comfort of some players is necessary to evolve the metagame, and push the game to its competitive limits.

> I understand that Screen can cause genuine problems for certain players, and I'm not trying to invalidate that. But not every mechanic has to accommodate every single individual circumstance at the expense of everyone else. There's a difference between making a game accessible and removing mechanics simply because some players cannot comfortably deal with them.

> I've always wanted to see screen in a competitive setting, as the way in which you play around it and enable and disable certain people on your team and the enemy team has always been intriguing to me.

I do understand this desire. Competitive games are much more fun and interesting to play when there are many viable approaches and tactics. Making screen viable has opened up new play-styles and new counters to existing play-styles. Making the metagame more diverse means that players are better-able to pick weapon kits and play-styles that bring them joy, and those newly-opened options aren't entirely Screen weapons either. Often, increasing the power of one part of the game can allow for new synergies with other parts of the game. This is a rare case where the curb-cut effect is inverted; by taking steps to make Splatoon more accessible, some players believe that the community risks making the metagame and the competitive landscape less interesting and varied.

And yet, despite the positive impacts that Screen's new-found competitive viability offers, these changes still discourage many otherwise-enthusiastic players from participating in Splatoon because of the accessibility issues they face with this special. This isn't a case where those people can simply go and play another weapon. If they participate in a match where any player on the enemy team has chosen a kit with Screen as a special, they need to face the very real risk of suffering migraines, disorientation, or even fainting or seizures if they are hit by the ability. In my opinion, this trade-off simply isn't worthwhile. I don't think that it is right for people to be rendered unable to play such a fun game competitively just because of medical conditions, disability, or neurodivergence.

However, Splatoon remains an incredibly-fast-paced game with an extremely high skill ceiling, meaning that being able to play at a high competitive level requires very well-coordinated fine motor skills, quick reaction times, and a strong ability to communicate and process lots of incoming information quickly. Those are all challenging skills, which some people simply do not have through no fault of their own. While it may not be the most scintillating gameplay to watch, there is definitely still plenty of fun to be had stumbling around in the lowest-level amateur non-Sendou game lobbies, but telling people that they must simply accept that without those requisite skills they simply cannot play the game competitively does not feel great to me, and it's not like those aspects of the game can be removed without also ruining the game. The fast pace, high skill expression, and demanding communication requirements of competitive Splatoon are what makes the game fun for so many people, including myself.

I suppose the problem lies in the placement of the line between "acceptable inaccessibility that forms core gameplay" and "unacceptable inaccessibility which needlessly prohibits players from enjoying the game". That line is not an easy thing to place, but I personally think that as soon as non-core game mechanics begin to negatively impact players in ways that those players cannot reasonably control, they become undesireable for a game that should be widely-accessible. There are other ways to produce similar effects of mass area denial and player diversion without specifically causing these accessibility issues, and so I don't consider Splattercolor Screen to be a core game mechanic. The series survived for 8 years without it, and would continue to thrive in its absence.

### A desire for consistency

Another common sentiment was that having Screen sometimes be banned, and sometimes not be banned introduced a frustrating level of inconsistency where players could not rely on the game being played with consistent set of allowed weapons.

> I've considered turning on the ban because I do not think it's a healthy competitive element to have weapons banned in some games for accessibility reasons and not in others.

It is curious that the Screen ban is not total. It is not uncommon for competitive games to have banned weapons, characters, or maps. In fact, there are many maps in Splatoon 3 that are banned for all Sendou.ink due to flaws in their design that can lead to uninteresting and unfair battles. Multiple players have suggested that it would be nicer to have a site-wide ban rather than having it be determined per-game. Personally, while I empathise strongly with this desire, I do not fully agree here. Splatoon has a very diverse set of weapons, and competitive players must be prepared to battle any number of different combinations of them, and so while consistent rules would be nice, I don't think it is a good idea to reduce the variety of options available to players except where it is beneficial to the comfort and inclusion of others. However, I have heard this sentiment shared often enough, especially by impacted players, that I think it should be given some consideration.

### The risk of malicious use

Another concern that players have raised is the possibility of players abusing the ban toggle to ban it purely to block compositions that their opponents intend to play, essentially seeking a competitive advantage.

> So right now, banning Screen is just a single click which makes it pretty easy for people without a medical or sensory issue to just ban it because they don't want to play against it.

> I don't think that's a reliable sample. That's a poll taken of dedicated community members. People who are [...] in environments where Screen can be banned. That gives people an incentive to vote against screen, even if they just find it annoying/mildly uncomfortable.

One of the developers of Sendou.ink said the following in a series of posts on Bluesky:

> The problem is that a lot of people really do ban it just because they don't want to fight it [...\]\[Bad actors] are far FAR from a minority [...]
> People should be able to play Screen in matches without being blocked by a bad actor, which is currently most of them. [...] Most of them as in most matches*

I don't discount this possibility. In fact, in the 2026 community census 13.6% of players who reported no sensitivity to Screen said that they would ban the special if they could. However, I don't think it is reasonable to assume a disingenuous intent for those respondents. There are many other reasons a player may wish to ban Screen, for example if a member of their team is sensitive to it, or if they are a content creator who does not wish to subject their audience to the associated sensory issues. Honestly, finding Screen incredibly annoying is a good enough reason to want to ban it, in my opinion, especially since wanting to ban a special is not the same as actually choosing to ban it in competitive play. The question in the survey did not differentiate between reasons for wanting to ban the special, and did not specify that banning it should only be done for accessibility reasons. Unfortunately, there is no available data on the percentage of Screen-insensitive players who have actually banned the special. Notably, the 14.4% of active Sendou.ink players who chose to ban screen are a smaller fraction than the 30% of survey respondents who reported being sensitive to Screen. In addition, if 14.4% of players choose to ban Screen (the fraction reported by Sendou.ink) in an 8-player game, the probability that at least one player has the option enabled is $1 - (1 - 0.144)^8 = 71.1\%$. The high frequency of bans isn't necessarily an indication of foul play; it is just how probabilities behave.

### The bias towards one's own comfort

While investigating community perspectives, I noticed a common thread amongst disabled people was an acknowledgement of perceived bias. Consider this quote from [Tesseract Dual's video](https://youtu.be/g-uY6Lk8JqQ) on Splattercolor Screen and Splatoon's competitive integrity:

> I personally have screen banned and have had it banned since the toggles existed because the sound is too much for me. I have autism. I have audio processing issues. I'm being transparent about this as I make the video. You know, I have biases as an individual. I have the ban enabled because I can find the audio to be overwhelming at times.

While integrity and transparency are positive traits, this acknowledgement feels somewhat discomforting to me. It feels as if, in anticipation of criticism, Tesseract has felt compelled to share deeply personal information given the potential for it to be seen as bias. In discussing this quote with her, she commented that she "felt like [she] needed to 'prove' in a way that [her] banning it was justified to preemptively minimize reasons for backlash", and that she was disheartened that she felt the need to say it anyway. While she did say that she was comfortable sharing this information, it is unreasonable for that kind of disclosure of personal medical information to be expected of anyone weighing in on the issue.

But we feel compelled to share it anyway. Earlier in this essay, I disclosed my own struggles with Screen, as a way to highlight the personal importance of this issue for me. This begs the question: why do we feel so compelled to share this information? In my opinion, this is indicative of a deeply-ingrained bias against marginalised individuals, where we feel compelled to share own relationship to issues of inequality, not just as a way to encourage empathy on the topic, but to combat accusations of a bias towards our own comfort. Those kinds of accusations aren't just imaginary self-victimising fictions, either. When the Cass Review into the use of puberty blockers in gender-affirming care was being conducted, they [intentionally excluded](https://www.mja.com.au/journal/2025/223/7/cass-review-does-not-guide-care-trans-young-people) contributions from clinicians who were experts in gender-affirming medicine, as well as co-authorship from transgender people. While the authors of the review never gave official reasons for the failure to seek input from transgender medicine experts and transgender people, their statements about wanting the review to be "independent" reveal their perception that lived experience and domain knowledge are sources of bias. As McNamara, et. al. put it in [*"An Evidence-Based Critique of 'The Cass Review' on Gender-affirming Care for Adolescent Gender Dysphoria"*](https://law.yale.edu/sites/default/files/documents/integrity-project_cass-response.pdf):

> The Review incorrectly assumes that clinicians who provide and conduct research in transgender healthcare are biased. Expertise is not considered bias in any other realm of science or medicine, and it should not be here.

This exclusion of marginalised people from discussions about our own well-being are incredibly common, and so the fact that people feel the need to be transparent about personal medical information in order to avoid this perception of bias is unfortunately unsurprising to me.

### Et cetera

Of course, there were a small number of hateful comments too, with some comments including victim blaming, insults, and for some reason, complaints about pronouns. These comments were disproportionately targeted at openly disabled or otherwise marginalised content creators who had voiced opinions on the matter. While these views are disingenuous and wrong, and I shall not be quoting them here, they should still be treated with the seriousness that all hatred deserves. It would be dishonest not to acknowledge the very real presence of ableism and marginalisation within competitive gaming communities.

And so, as complaints about the ban system rose in volume, the developers of Sendou.ink started to look for a compromise.

## How to redesign a competitive ban

The Sendou.ink team's first attempt at redesigning their system to accommodate this issue was, to be frank, not good. They planned to reset the status of the toggle, and require moderator approval to toggle the option on. This approach would have had a multitude of problems:

- Likely-disabled individuals would need to create a support request, risking arbitrary denial on the whim of a moderator.
- These support requests could take days or weeks to fulfil.
- The added effort required to get the option enabled for one's account would disproportionately impact disabled and neurodiverse players, especially those who struggle with executive function.
- There was a risk that some players may not see the notification telling them of the change, and so could be hit by Splattercolor Screen unexpectedly in a future tournament.

Fortunately, after significant community pushback, the development team decided to reconsider their approach. They took time to consult with community members, including tournament organisers and disabled players. Their updated design was released a few days later:

- All players had the Screen ban toggle reset, and were sent a platform notification informing them of the change.
- When they visit the page and attempt to change the toggle, they are shown a dialog that explains in detail what the option does and who it is for.
- If they choose to enable the ban, they cannot disable it without opening a support ticket.
- Tournaments can no-longer choose to ignore player preferences for the Screen ban.

![[sendou_ban_new.png|A screenshot of the new dialog for banning Screen on Sendou. It has a bold heading saying "Splattercolor Screen will be banned in all your matches: for you, your teammates and your opponents." It then lists banned weapons, warns "This setting is one-way. Once it is on, you and your teammates can't play these weapons either, and only the staff can turn it off.", then explains "Splattercolor Screen is disorienting by nature. For some people it is more than that and causes headaches or other physical symptoms. This setting exists for them."]]

While this is clearly better than the initial proposal, my personal feelings on it are still mixed. It does a massively better job at communicating the purpose of the option, in a way that reminds me of [how the notoriously-challenging platformer Celeste communicates about its assist mode](https://youtu.be/NInNVEHj_G4), and the fact that a tournament organiser can't decide to ignore the accessibility needs of their players anymore is a significant positive. Unfortunately, it has the risk that players may miss the notification warning of the change, and the one-way nature of the toggle means that people cannot enable and disable the option easily as their needs change. For example, while I am very sensitive to the sound effects on some days, I can manage on others, and so given the option, would want to allow my teammates and opposition to pick Screen weapons on days where I would be able to manage it. To test whether my opinions aligned with the rest of the community, I designed and run a survey to gauge opinions on Splattercolor Screen and the changes to the ban[^4]. In particular it was intended to understand:

- Community opinions on Splattercolor Screen.
- How the new banning system has impacted player decisions to ban the special.
- How the new banning system impacted fairness of Sendou-managed games.
- How the new banning system impacted accessibility of Sendou-managed games.

In addition, this survey sought out detailed perspectives, some of which I have quoted in this article. For full information on this survey, please see this GitHub repo, linked in footnote[^4]. It includes the code I used for data analysis, and documentation on my survey's design.

[^4]: You can find further details on this survey, including the code I used for data analysis, and a selection of charts generated from the responses at [GitHub: MaddyGuthridge/splattercolor-screen-analysis](https://github.com/MaddyGuthridge/splattercolor-screen-analysis).

## What does the community think?

The most apparent finding in the survey results was that the competitive community does not have a high opinion of Splattercolor Screen. Almost 60% of respondents described Splattercolor Screen as annoying, and over 1/3 described it as infuriating to play against. While people did recognise the special's positive attributes, with about half saying it is strategically interesting and the majority agreeing it is unique, very few respondents saw the special as mechanically deep, demanding a high level of skill, or fun to play against. Respondents who were sensitive to Screen were much more likely to see it as disruptive, infuriating to play against, infuriating to play with, punishing, and overtuned (ie unnecessarily powerful).

![[screen_opinions.png|A horizontal bar graph showing the aggreement with various adjectives to describe Screen]]

<details>
<summary>Click for a detailed breakdown of the chart info</summary>

<em>Opinions on Splattercolor Screen</em>

<table>
  <thead>
    <tr>
      <th></th>
      <th scope="col">
        All respondents
      </th>
      <th scope="col">
        Screen-sensitive players
      </th>
      <th scope="col">
        Screen-insensitive players
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">
        Unique
      </th>
      <td>
        62.5%
      </td>
      <td>
        65.2%
      </td>
      <td>
        61.2%
      </td>
    </tr>
    <tr>
      <th scope="row">
        Annoying
      </th>
      <td>
        59.7%
      </td>
      <td>
        56.5%
      </td>
      <td>
        61.2%
      </td>
    </tr>
    <tr>
      <th scope="row">
        Disruptive
      </th>
      <td>
        48.6%
      </td>
      <td>
        60.9%
      </td>
      <td>
        42.9%
      </td>
    </tr>
    <tr>
      <th scope="row">
        Strategically interesting
      </th>
      <td>
        48.6%
      </td>
      <td>
        47.8%
      </td>
      <td>
        49.0%
      </td>
    </tr>
    <tr>
      <th scope="row">
        Infuriating to play against
      </th>
      <td>
        33.3%
      </td>
      <td>
        56.5%
      </td>
      <td>
        22.4%
      </td>
    </tr>
    <tr>
      <th scope="row">
        Easy
      </th>
      <td>
        27.8%
      </td>
      <td>
        21.7%
      </td>
      <td>
        30.6%
      </td>
    </tr>
    <tr>
      <th scope="row">
        Infuriating to play with
      </th>
      <td>
        25.0%
      </td>
      <td>
        43.5%
      </td>
      <td>
        16.3%
      </td>
    </tr>
    <tr>
      <th scope="row">
        Thematically resonant
      </th>
      <td>
        25.0%
      </td>
      <td>
        21.7%
      </td>
      <td>
        26.5%
      </td>
    </tr>
    <tr>
      <th scope="row">
        Boring
      </th>
      <td>
        22.2%
      </td>
      <td>
        17.4%
      </td>
      <td>
        24.5%
      </td>
    </tr>
    <tr>
      <th scope="row">
        Fun to play with
      </th>
      <td>
        20.8%
      </td>
      <td>
        8.7%
      </td>
      <td>
        26.5%
      </td>
    </tr>
    <tr>
      <th scope="row">
        Punishing
      </th>
      <td>
        15.3%
      </td>
      <td>
        26.1%
      </td>
      <td>
        10.2%
      </td>
    </tr>
    <tr>
      <th scope="row">
        Fun to play against
      </th>
      <td>
        9.7%
      </td>
      <td>
        4.3%
      </td>
      <td>
        12.2%
      </td>
    </tr>
    <tr>
      <th scope="row">
        Powerful
      </th>
      <td>
        8.3%
      </td>
      <td>
        4.3%
      </td>
      <td>
        10.2%
      </td>
    </tr>
    <tr>
      <th scope="row">
        Underpowered
      </th>
      <td>
        6.9%
      </td>
      <td>
        4.3%
      </td>
      <td>
        8.2%
      </td>
    </tr>
    <tr>
      <th scope="row">
        Overtuned
      </th>
      <td>
        5.6%
      </td>
      <td>
        13.0%
      </td>
      <td>
        2.0%
      </td>
    </tr>
    <tr>
      <th scope="row">
        Mechanically deep
      </th>
      <td>
        5.6%
      </td>
      <td>
        4.3%
      </td>
      <td>
        6.1%
      </td>
    </tr>
    <tr>
      <th scope="row">
        Demanding a high level of skill
      </th>
      <td>
        2.8%
      </td>
      <td>
        0.0%
      </td>
      <td>
        4.1%
      </td>
    </tr>
  </tbody>
</table>
</details>

I hypothesise that this annoyance and general dislike of the special may contribute to the fraction of non-impacted players banning it, although further study comparing these sentiments against other specials would be required to determine how unique this dislike is.

Another interesting finding is the change in utilisation for the Screen ban feature on Sendou.ink. The fraction of screen-insensitive players who intend on banning the special went down pretty significantly, and the fraction of screen-sensitive players intending on banning it went up, perhaps due to increased awareness. However, due to the preference being reset as a part of the change, I worry that the actual percentage of players banning it for accessibility reasons has gone down due to players not realising that their preference was reset. One survey respondent stated "the fact they reset all screen ban toggles is particularly annoying, especially since this is my first time hearing about it". *I am still awaiting data from Sendou.ink to test this hypothesis, and will update this section once data is available.*

![[sendou_ban_changes.png|A dumbbell chart showing how the fraction of players banning the special changed in reflection of the updates to Sendou]]

<details>
<summary>Click for a detailed breakdown of the chart info</summary>

<em>Change in Sendou.ink Screen ban utilisation</em>

<table>
  <thead>
    <tr>
      <th></th>
      <th scope="col">
        All respondents
      </th>
      <th scope="col">
        Screen-sensitive players
      </th>
      <th scope="col">
        Screen-insensitive players
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">
        Before
      </th>
      <td>
        33.3%
      </td>
      <td>
        71.4%
      </td>
      <td>
        14.3%
      </td>
    </tr>
    <tr>
      <th scope="row">
        After
      </th>
      <td>
        31.2%
      </td>
      <td>
        76.2%
      </td>
      <td>
        9.3%
      </td>
    </tr>
  </tbody>
</table>
</details>

Opinions on the impact that these changes had on fairness and accessibility were more mixed. While participants from all demographics considered the changes to be reasonably more fair and accessible, some screen-sensitive players considered the change to be significantly less accessible. Perhaps it could be explained by frustration with the poor communication surrounding the reset. Sadly the comments on this did not reveal much further insight into this discrepancy.

![[fairness_impact.png|A bar graph showing opinions onthe impact of the Sendou change on fairness]]

<details>
<summary>Click for a detailed breakdown of the chart info</summary>

<em>Screen ban changes impact on fairness</em>

<table>
  <thead>
    <tr>
      <th></th>
      <th scope="col">
        All respondents
      </th>
      <th scope="col">
        Screen-sensitive players
      </th>
      <th scope="col">
        Screen-insensitive players
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">
        Much less fair
      </th>
      <td>
        1.7%
      </td>
      <td>
        0.0%
      </td>
      <td>
        2.6%
      </td>
    </tr>
    <tr>
      <th scope="row">
        Slightly less fair
      </th>
      <td>
        22.0%
      </td>
      <td>
        15.0%
      </td>
      <td>
        25.6%
      </td>
    </tr>
    <tr>
      <th scope="row">
        About as fair as before
      </th>
      <td>
        23.7%
      </td>
      <td>
        35.0%
      </td>
      <td>
        17.9%
      </td>
    </tr>
    <tr>
      <th scope="row">
        Slightly more fair
      </th>
      <td>
        44.1%
      </td>
      <td>
        40.0%
      </td>
      <td>
        46.2%
      </td>
    </tr>
    <tr>
      <th scope="row">
        Much more fair
      </th>
      <td>
        8.5%
      </td>
      <td>
        10.0%
      </td>
      <td>
        7.7%
      </td>
    </tr>
  </tbody>
</table>
</details>
<br>

![[accessibility_impact.png|A bar graph showing opinions onthe impact of the Sendou change on accessibility]]

<details>
<summary>Click for a detailed breakdown of the chart info</summary>

<em>Screen ban changes impact on accessibility</em>

<table>
  <thead>
    <tr>
      <th></th>
      <th scope="col">
        All respondents
      </th>
      <th scope="col">
        Screen-sensitive players
      </th>
      <th scope="col">
        Screen-insensitive players
      </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">
        Much less accessible
      </th>
      <td>
        7.9%
      </td>
      <td>
        14.3%
      </td>
      <td>
        4.8%
      </td>
    </tr>
    <tr>
      <th scope="row">
        Slightly less accessible
      </th>
      <td>
        12.7%
      </td>
      <td>
        4.8%
      </td>
      <td>
        16.7%
      </td>
    </tr>
    <tr>
      <th scope="row">
        About as accessible as before
      </th>
      <td>
        42.9%
      </td>
      <td>
        52.4%
      </td>
      <td>
        38.1%
      </td>
    </tr>
    <tr>
      <th scope="row">
        Slightly more accessible
      </th>
      <td>
        33.3%
      </td>
      <td>
        23.8%
      </td>
      <td>
        38.1%
      </td>
    </tr>
    <tr>
      <th scope="row">
        Much more accessible
      </th>
      <td>
        3.2%
      </td>
      <td>
        4.8%
      </td>
      <td>
        2.4%
      </td>
    </tr>
  </tbody>
</table>
</details>
<br>

It was clear from the perspectives shared by impacted players in my survey that this situation had deeply affected them.

> The discussion on making it harder to ban it or removing bans outright solely because the special got stronger and not due to any accessibility changes didn’t feel great. It felt like the safety of myself and others like be was contingent on the special being in a weak spot rather than being accessible.

It is clear that these kinds of discussions, where disabled people are thrust into the limelight, do not have a positive impact on our mental health. As a transgender person, I am frequently the centre of attention in news and politics, but it is not something that I think it is possible to get used to. The way that the disabled Splatoon community feels about this is something I empathise with deeply.

## The tragedy of compromise

This is the unfortunate reality of inclusivity towards disabled people. So often, external forces push for compromises on efforts to include us, and so often those compromises end up making life worse for us. Obviously, the silly game with cephalopods is a relatively minor concern in the grand scheme of things, but the experience that the disabled Splatoon community has gone through has many parallels with our experiences in "the real world". To explain this, we need to briefly explore binary classification.

Let's imagine we want to stop people from banning Splattercolor Screen unless they are sensitive to its effects. We would describe the way we enforce this goal as a "test", where if the user is determined to be banning Screen arbitrarily, the "test result" is a "positive". With this in mind, if a user wants to ban screen, has no valid reason[^5] to do so, and is caught by our system, then that case is a "true positive". If a user with a valid reason to ban Screen is successfully able to do so using our system, that would be a true negative. Both of those outcomes are the intended behaviour of our system. The problem is that any such system is imperfect, and so sometimes a user who wants to arbitrarily ban Screen would be allowed to (a false negative), and sometimes a user who needs to ban Screen for a valid reason is not able to (a false positive). As such, the goal when designing such a system is to maximise true positives and negatives, and to minimise false positives and negatives.

[^5]: It should be noted that while I use "valid reason" to refer to the perspective of some community members that "you must only ban screen if it adversely impacts you due to sensory issues", this is a framing I personally disagree with. I am exploring this framing specifically to point out problems with it.

The problem is that for any reasonably complex system, you cannot do both. Any effort to increase the number of true positives will inevitably also increase the number of false positives, and vice versa. Essentially, by making it harder for people to arbitrarily ban Screen, one also makes it harder for those who need to ban it to do so. This is especially challenging when it comes to disabled people, because we are often disproportionately affected by efforts to dissuade false negatives. For example, disabled folks who struggle with executive function will find it much more difficult to find the motivation to jump through hoops to get their needs met, and disabled folks with limited energy may be unable to muster up the effort required to perform said jumping. However difficult the acrobatics demanded of people cheating the system are, they will be multitudinously more challenging for disabled people.

This is a form of disability discrimination that is exceptionally subtle, but is especially horrible to manage. I work as a tutor at my university, and through my work over the past few years have observed significant changes in the way that students complete assignments; namely that they don't do it themselves anymore, instead cheating with AI. This has led to significant changes in the way we assess student knowledge, with university courses largely moving towards in-person supervised exams. The supervision in these exams means that it is far less likely for students to cheat. However, it is far harder to accommodate the needs of disabled students when their assessment happens in a set place, at a set time, for a set duration, and in a set format. While system do exist to help accommodate the needs of disabled students, many that I have spoken to still feel that they are disproportionately disadvantaged in exam-style assessments. It simply isn't possible to provide such a wide range of accommodations when an assessment has a rigid structure and short duration. In fact, I have heard that some university courses outright refuse to offer certain necessary accommodations for especially disabled students, instead leaving them to fail the course when they are unable to complete the exam in its standard format.

For another example, in Australia, our National Disability Insurance Scheme (NDIS) has [faced increasing budget cuts](https://www.abc.net.au/news/2026-12-11/cuts-to-ndis-condemned-by-advocates/107488992), which have caused the agency to clamp down on the companies that provide for the disabled people the Scheme supports, with tedious justification of people's needs being required more and more frequently. Failure to justify one's need for the support that the scheme offers means that support will be abruptly cut off, often with very little notice. For example, Keely Ford, a disabled woman from Ballarat [reportedly](https://www.abc.net.au/news/2026-12-14/woman-with-disability-in-hospital-after-ndis-cuts/107480266) had her provider's requests to fund additional specialised care rejected despite repeated requests from her therapists and doctors. As a consequence, she is now forced to live in a hospital permanently. One person I spoke to told me that they were never able to access care through the NDIS because of the ludicrously strict requirements, meaning that they instead need to repeatedly gather medical documentation and reapply for other forms of government support every three months. They told me that if they ever failed to do so, their government-subsidised housing and other funding would be cut off with barely a month's warning. A person I spoke to who was permitted access to the NDIS due to a combination of severe disabilities and chronic illnesses that render them unable to ever work enough to support themself meaningfully told me that it was likely that they would be cut out of the system, because it sees them and others with their conditions as "scammers".

> I have to constantly prove my conditions. They will call randomly and if you don't pick up the phone, they tend to cut your funding.

The thing that frustrates me the most about these cost-cutting measures don't even give that much meaningful benefit. Caring for someone in hospital indefinitely is almost definitely more expensive than providing at-home care. Even in cases where people's accessibility needs aren't severe enough to warrant full-time hospitalisation, if a professional carer cannot help them meet their needs, then they will likely need to be supported by family members, effectively making those family members less-able to contribute towards society through their own work. Even if these crackdowns were financially viable, the way that they can force carers (at least partially) out of the workforce is a significant economic frustration. Importantly though, it should be noted that even though those arguments do seemingly support the idea of caring for disabled people, their reductive view of people only being worth the financial benefit they bring to the world is emblematic of a deeply-flawed hyper-capitalistic worldview. In Nazi Germany, similar arguments about the productivity impact on carers were instead used to justify the eugenicist extermination of disabled and neurodivergent people.

In addition, the actual cost-saving effectiveness of these measures is debated. A $1.35-billion-dollar investment towards preventing fraud in the NDIS has [so far only yielded](https://www.ndis.gov.au/news/11698-stronger-ndis-integrity-controls-save-billions) $1.2 billion dollars in prevented payments (although it should be noted that this investment continues to 2029). However, at the same time, the frequency of rejected funding claims is now [reportedly](https://schemebrief.au/data/ndia-integrity-figures-2025-26/) over 50%. While preventing fraud in the system is an incredibly important issue, the decrease in false negatives has inevitably led to an increase in false positives, with disabled people finding themselves unable to access the support they need. I suppose if 100% of claims are rejected, then there will be no fraud, at least.

But the unfortunate reality is that compromises sometimes need to be made. Educational institutions need to protect the integrity of the qualifications they provide, and so must take steps to prevent the use of AI in assessments where it is disallowed, the NDIS needs to prevent fraud and ensure that its funds primarily go towards disabled people that need them, and some people (however rightly or wrongly) really want to play Splattercolor Screen sometimes. The problem is that the needs of disabled people always seem to be the last priority when deciding how to address these issues. Sharon L. Snyder and David T. Mitchell argue in their book *Cultural Locations of Disability* that this consistent othering and refusal to include disabled people in wider society serves to ostracise us, "depositing us" in systems designed to keep us isolated from the rest of humanity's supposedly-civilised society, so that our differences may be "pathologized" and "taxonomized" in a "hygienic drive toward the valorization of perfection and normalization"; essentially, they claim that this kind of behaviour is the echo of past eugenicist world-views.

## Wait a second, did I just call the competitive Splatoon community eugenicist?

No, I did not. I am simply drawing attention to parallels, which philosophers consider to be echoes of eugenicist movements. As I hope the numerous parallels I have drawn clarify, the fight for disability inclusion permeates through all of society and its systems. The impact in Splatoon is notable only in that it is a current source of discourse for its community. The reason I discuss these parallels is to raise awareness of systemic injustices faced by disabled people. Splattercolor Screen is a comparative nonissue compared to the real-world struggles disabled people face on a daily basis. However, for those of us who love Splatoon, effort to ensure we are included makes an enormous difference to our ability to be a part of a thriving and diverse community; and to be clear, Splatoon is for the most part, a thriving and diverse community. To me, this is all the more reason for us to be a bastion of inclusivity and diversity. If we can manage it in our community, perhaps we can manage it for the rest of the world.

## Conclusion: how do we fix this?

It's an unfortunate situation. Disabled folks should not be excluded from their interests and passions, whether those are in Splatoon, or anything else. We should not need to ask permission in order to live. It is fortunate that Sendou.ink took the time to consider our needs in their decision-making. While their compromise is imperfect, the effort is still meaningful to me. With some minor refinements to their banning system, such as the ability to toggle it at-will again, and better communication of the feature, I think it will be an excellent approach to meeting the needs of disabled players, all with minimal sacrifice of competitive integrity.

The problem is that this is a compromise that shouldn't be asked of Sendou.ink. In other video games, there are many other attacks that are used to cause similar displacement without negatively impacting the experience of disabled players. Despite an initial patch resolving the most-pressing concerns, the accessibility concerns surrounding Screen have remained in the game for three years at this point. Our playerbase deserves better. If I were to change the special, I would try to maintain the "loss of information" aspect of the special without purposefully disorienting players.

- Instead of applying a greyscale filter to make it harder to see enemies and colours, I would maintain the same view, but hide all heads-up-display elements and disable the game map, making it harder for a player to determine the state of the game without causing a drastic visual shift.
- Instead of playing jarring static to make it harder to hear enemies and game events, I would apply a low-pass filter onto all game audio. This would have a similar impact, but could be easily cross-faded over a half-second or so in order to avoid the drastic transition.

The concepts of wide area disruption and causing a loss of information to players are very interesting. I just wish they were explored in ways that were more accessible. The only people who can truly fix this are Nintendo. If you are impacted by Screen, it is worth contacting their feedback team to let them know how it impacts you. It sucks that all we can do is send feedback and hope, but unfortunately the developer-player relationship is extractive, not reciprocal. Without sufficient indication that players are put off playing the game, I don't think Nintendo will see fixing this as a financially-viable investment.

As a close friend put it in an infodump that I am begging for her to turn into its own blog post:

> The extractive model, unlike the human baseline which rewards diversity (which was evolved as such because of the unpredictability of the Pleistocene era meaning ability to respond quickly to changing environments - adaptability - was important), rewards (and can only be stable with) precise homogeneity and majoritarianism.

Unfortunately, society at large is pretty difficult to fix, so for the time being perhaps we can focus on improving our communities on a small scale. While I am personally ambivalent, it is clear that a significant portion of the community wants a total ban of Screen until its accessibility issues are fixed properly, and I think that is a discussion that we should have. Just because it isn't fully what I desire doesn't mean it wouldn't be overall best for the community. At the very least, I hope we do not see similar issues with special attacks in future versions of Splatoon.

In many ways, Splatoon shows us a reflection of how our world could be. They have walkable cities, a thriving culture, visible queer representation, an excellent public transit network, and only one ultra-shady megacorporation that exploits its workers in an effort to genocide and colonise another sapient species (a discussion for another essay). I hope that as a community, we can work to embody the inclusivity we wish would be reflected in the world at large. Things won't get better unless we actively work to ensure that an inclusive world is the norm for everyone.

In solidarity, until next time,<br>
Maddy Guthridge (she/they)

-----

Copyright 2026 Maddy Guthridge. All rights reserved.

## Credits

There are an enormous number of people I would like to thank, who helped contribute towards this essay. In particular, I would like to thank:

- Radha, who provided a subset of data from the 2026 Splatoon Community Census. Their insightful comments on my data analysis and feedback on my own survey design were incredibly helpful for ensuring my analysis and conclusions were accurate.
- My close friends in the disabled community who shared their experiences in detail, and helped to point out instances of poor phrasing and incorrect terminology. I hope that no accidentally ableist subtext remains. If any does, please tell me, so I can correct it.
- The many survey participants who gave invaluable insight into Splatoon's competitive community and its relationship with Splattercolor Screen.
- Sendou (the person), who took time out of his busy life to provide helpful data and insights into the Screen banning system.
- The rest of the Sendou.ink team, who were receptive to feedback, and took the time to consider the needs of the disabled community while navigating this complex situation.

## Changelog

- *December 28th 2026*: correct typos, add footnote on the "valid reason" framing for Screen bans.

## Footnotes