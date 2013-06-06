Comfortable mexican sofa provides editable snippets on a per-site basis (sites can be mirrored, e.g. per locale).

You can integrate it with rails_email_preview with a simple helper:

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
                       edit_cms_admin_site_snippet_path(site_id: site.id, id: snippet.id, from_email: true, snippet: prefill_from_default||nil)
                     else
                       new_cms_admin_site_snippet_path(site_id: site.id, from_email: true, snippet: {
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
    
The helper above will render content from CMS, and also add an appropriate Edit in CMS link when rendered in email preview.

Notice how we pass `from_email=true` to the CMS in the helper. This is so that we can override CMS to only show the form and no navigation.

Place this in `app/views/layouts/cms_admin/_body.html.haml`

    %body#comfy{:class => "c-#{params[:controller].slugify} a-#{params[:action].slugify}"}
      = cms_hook :header
      - if params[:from_email]
        .body-wrapper
          .center-column{:style => 'margin:0'}
            = render :partial => 'layouts/cms_admin/center'
      - else
        .body-wrapper
          .left-column
            .left-column-content
              = render :partial => 'layouts/cms_admin/left'
          .right-column
            .right-column-content
              = render :partial => 'layouts/cms_admin/right'
          .center-column
            = render :partial => 'layouts/cms_admin/center'
            = render :partial => 'layouts/cms_admin/footer'

Now in your email you view can do:

    # my_email.html.slim
    = cms_email_snippet

Note that you can use undocumented `{{cms:helper:}}` tag to call methods with string arguments from the rendering context, e.g.:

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