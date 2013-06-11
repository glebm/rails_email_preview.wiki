![CMS integration screenshot](http://screencloud.net//img/screenshots/b000595dbd13ae061373fd1473f113ba.png)

Comfortable mexican sofa provides editable snippets on a per-site basis (sites can be mirrored, e.g. per locale). REP comes with CMS integration.

Simply add this to an initializer:

    require 'rails_email_preview/integrations/comfortable_mexica_sofa'

This will make `cms_email_subject` and `cms_email_snippet` methods available to your mailers; when rendered in preview, this will add an `Edit` link to the content, and will customize the edit page.

Now in your email you can use subject and body from an automatically associated CMS snippet: 

    # my_mailer.rb
    def my_email
      # you can provide values to be interpolated with %{}
      mail subject: cms_email_subject(some_var: "value"), ...
    end

    # my_email.html.slim
    = cms_email_snippet 

Note that you can use `{{cms:helper:}}` tag to call methods with string arguments from the rendering context, e.g.: - _need link to cms helper docs here!_

    # confirmation_email.html.slim
    # define method for use within the snippet as {{cms:helper:confirm_link:Confirm your account}}
    ruby:      
      def confirm_link(text = '')
        link_to text, confirmation_url(@resource, confirmation_token: @resource.confirmation_token)
      end
    = cms_email_snippet

You can also put multiple snippets in the email body, and each will get its own edit link:

    = cms_email_snippet cms_email_id + '-first'
    = cms_email_snippet cms_email_id + '-second'

If you are like me, and prefer to write your emails in markdown, add this to your mailer helper:

    def cms_email_snippet(*args)
      Kramdown::Document.new(super).to_html.html_safe
    end