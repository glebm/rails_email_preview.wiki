Comfortable mexican sofa provides editable snippets on a per-site basis (sites can be mirrored, e.g. per locale).

You can integrate it with rails_email_preview with a simple helper:

    module MailerHelper

      def email_id
        "#{controller.class.name.underscore}-#{action_name}"
      end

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