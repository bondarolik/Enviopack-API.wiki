Idealmente crear un Service que va a trabajar con la GEMa. De esta manera separar toda la lógica de Enviopack de su código Rails. 

```ruby
class EnviopackService
  def initialize
    # Defaults
    api_url    = Rails.application.secrets.shipping["enviopack_url"]
    api_key    = Rails.application.secrets.shipping["enviopack_key"]
    api_secret = Rails.application.secrets.shipping["enviopack_secret"]

    valid_for_refresh = Time.current.to_time

    begin
      # Find data of last use
      webhook = Webhook.find_by_app_name(api_key)  
      if webhook.present?
        # Update or create tokens
        if webhook.valid_through.present? && valid_for_refresh > webhook.valid_through.to_time
          @client = EnviopackApi::Auth.new(api_key, api_secret).refres(refresh_token)
          valid_through = Time.now + 4.hours
          webhook.update_attributes(access_token: result.token, refresh_token: result.refresh_token, valid_through: valid_through)
        elsif webhook.valid_through.present? && valid_for_refresh < webhook.valid_through.to_time
        else
          @client = EnviopackApi::Auth.new(api_key, api_secret).auth
        end

        @access_token = webhook.access_token
        @refresh_token = webhook.refresh_token
      end          
    rescue
      Rails.logger.info "Webhook Not Present"
    end
  end # initialize

  def access_token
    return @access_token
  end

  def refresh_token
    return @refresh_token
  end

  def api_url
    return @api_url
  end

  def api_key
    return @api_key
  end

  def api_secret
    return @api_secret
  end

  # Your code goes here
  # ...
end
```