Comfortable mexican sofa provides editable snippets on a per-site basis (sites can be mirrored, e.g. per locale).

You can integrate it with [Rails Email Preview](https://github.com/glebm/rails_email_preview) with a simple helper:

    module MailerHelper
      # tie mailer/action with CMS identifiers
      def email_id
        "#{controller.class.name.underscore}-#{action_name}"
      end

      # render email snippet, with edit link if in preview
      def cms_email_snippet(email_id = self.email_id)
        snippet_id = "email-#{email_id}"
        site       = Cms::Site.find_by_locale(I18n.locale)

        # Fallback to default locale: (# prefill)
        unless (content = cms_snippet_content(snippet_id, site).presence)
          default_site     = Cms::Site.find_by_locale(I18n.default_locale)
          fallback_content = cms_snippet_content(snippet_id, default_site).presence
        end
        result = Kramdown::Document.new(content || fallback_content).to_html.html_safe

        # If rendering in preview, add edit/create lnk
        if caller.grep(/emails_controller/).present?
          snippet = site.snippets.find_by_identifier(snippet_id)

          label    = "#{email_id.sub('-', ' / ').humanize} (#{I18n.locale})"
          cms_path = if snippet
                       unless content
                         prefill_from_default = {label: label, content: default_site.snippets.find_by_identifier(snippet_id).content}
                       end
                       edit_cms_admin_site_snippet_path(site_id: site.id, id: snippet.id, snippet: prefill_from_default||nil)
                     else
                       new_cms_admin_site_snippet_path(site_id: site.id, snippet: {
                           label:        label,
                           identifier:   snippet_id,
                           category_ids: [site.categories.find_by_label('email').try(:id)]
                       })
                     end

          result = link_to('✎ Edit text', cms_path, style: 'display: block') + result
        end
        result
      end
    end
    
The helper above will render content from CMS, and also add an `✎ Edit text` link when rendered in email preview.

For better user experience we can override CMS to hide all navigation and just show the form when rendered from Rails Email Preview.

Add this to CMS initializer:

    ComfortableMexicanSofa::ViewHooks.add :header, 'layouts/cms_admin/hide_nav_in_iframe'

And place this under `app/views/layouts/cms_admin/_hide_nav_in_iframe.html.slim`

    -# Hide nav when rendering inside rails_email_preview
    javascript:
      jQuery(function($) {
        if (window.parent && /email/.test(parent.location.href)) {
          $('.left-column,.right-column').hide();
          $('.center-column').css('margin', 0);
        }
      });


Now in your email you view can do:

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

You can also put multiple snippets in an email, and each will get its own edit link:

    = cms_email_snippet email_id + '-first'
    = cms_email_snippet email_id + '-second'

This is what the end result looks like:

![CMS integration screenshot](http://screencloud.net//img/screenshots/c3437edd8cdd52dbff58663a0b30d6ca.png)