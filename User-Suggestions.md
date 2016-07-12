Let's discuss how we can improve the user experience.

1) The error message displayed when user is trying to configure the plugin for the first time is not descriptive enough.

"There aren\'t any sites associated with this account. Maybe you want to create a site?')
                . ' '
                . '<a href="https://disqus.com/admin/register/" target="_blank">'
                . dsq_i('Create a site')
                . '</a>'"

This can be replaced with the following message: 
"Please ensure that you have created a Disqus site. You can do so by logging in to your <a href="https://disqus.com/admin/register/" target="_blank">Disqus account</a>."

