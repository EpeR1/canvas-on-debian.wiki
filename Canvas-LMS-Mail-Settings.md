# Outgoing Mail 

Outgoing mail settings are in the `/var/canvas/config/outgoing_mail.yml`, (where the /var/canvas is your canvas-root)  
You can choose **SMTP over SSL**, or **SMTP over STARTTLS** or **Sendmail/Postfix-pickup** modes for email delivery service.  
The **domain** field is required.
The **outgoing_address** field is (strongly) recommended. 

An example for **Sendmail:**  

    production:
      delivery_method: "sendmail"
      domain: "canvas.example.com"
      outgoing_address: "canvas@canvas.example.com"
      default_name: "Your Canvas Application"

For **SMTP over SSL:**  

    production:
      delivery_method: "smtp"
      enable_starttls_auto: "false"
      openssl_verify_mode: "none"  # or peer
      tls: "false"
      address: "smtp.server.example.com"
      user_name: "smtp-user-name"
      password: "smtp-user-password"
      authentication: "plain" # plain, login, or cram_md5
      port: "465"
      domain: "canvas.example.com"
      outgoing_address: "canvas@canvas.example.com"
      default_name: "Your Canvas Application"



For **SMTP over STARTTLS:**

    production:
      delivery_method: "smtp"
      enable_starttls_auto: "true"
      openssl_verify_mode: "none"  # or peer
      tls: "true"
      address: "smtp.server.example.com"
      user_name: "smtp-user-name"
      password: "smtp-user-password"
      authentication: "plain" # plain, login, or cram_md5
      port: "587"
      domain: "canvas.example.com"
      outgoing_address: "canvas@canvas.example.com"
      default_name: "Your Canvas Application"

More info about Rails Action Mailer are [here](https://guides.rubyonrails.org/action_mailer_basics.html)


# Incoming Mail 