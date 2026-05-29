---
layout: default
title: Beaverdam Field
---
# Beaverdam Field

This site's purpose is to collect information about what's happening with the Beaverdam Field (408 Beaverdam Road) located across from Revol Church.

Revol Church was given the land a couple years ago by the previous church, and is now working on selling it. 

Many people weren't aware of this, so I decided to make a website that'd have some basic information about it.

<div class='raising-money'>
	There's a community effort going on to raise money to buy this land, protect the stream and surrounding habitat, and make it a permanent public space.
	<br /><br />

	If you're interested in learning more and potentially donating, please <a href="mailto:ctodd405@gmail.com">contact Chris</a>.
</div>

<p><em>Note: This website is not affiliated with the <a href="https://beaverdamvalleyna.org/">Beaverdam Valley Neighborhood Association</a></em></p>

## Latest Posts

{% if site.posts and site.posts.size > 0 %}
<ul>
	{% for post in site.posts %}
		<li>
			<a href="{{ post.url | relative_url }}">{{ post.title }}</a>
			({{ post.date | date: "%B %-d, %Y" }})
		</li>
	{% endfor %}
</ul>
{% endif %}

## Contact 📧

If you have any information that'd be helpful to get onto this site, or if you want to correct anything on here, please <a href="mailto:info@beaverdamfield.com">let me know</a>!
