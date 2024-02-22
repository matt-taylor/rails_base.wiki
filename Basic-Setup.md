# Setup

## RailsBase Config file
RailsBase needs some basic configuration to function. The following configuration file is needed for the insane amount of customization that RailsBase offers ([List of Configurable options](https://github.com/matt-taylor/rails_base/blob/main/examples/rails_base_config.rb))
```ruby
# config/initializers/rails_base_config.rb
RailsBase.configure do |config|
  # Rails base is filled with some sane defaults.
  # This file is not necesary and can also be used with ENV variables
end

```

### Email Setup
Email is a requirment for authenticaiton with RailsBase. Google Mail offers a free option to mail from any account.

Add the following to the rails base configuration:
```ruby
# config/initializers/rails_base_config.rb
RailsBase.configure do |config|
  # ...
  config.mailer.from = '<user_name>'
  config.mailer.password = '<app_password>'
  # ...
end

```

### MFA/2FA setup
MFA/2FA is enabled with Twilio and an account with Twilio account is required. [Twilio Sign up](https://www.twilio.com/try-twilio)
Please note that twilio has a test credentials that do not require you to spend credits sending a text message
```ruby
# config/initializers/rails_base_config.rb
RailsBase.configure do |config|
  # ...
  config.mfa.twilio_sid = '<twilio_sid>'
  config.mfa.twilio_auth_token = '<twilio_auth_token>'
  config.mfa.twilio_from_number = '<twilio from number>'
  # ...
end

```


#### When MFA is not desired or do not want to pay for Twilio
MFA and 2FA can is not a requirement, but it must be turned off explicitly. To turn this feature off add the following to the configuration:
```ruby
# config/initializers/rails_base_config.rb
RailsBase.configure do |config|
  # ...
  config.mfa.enable = false
  # ...
end

```

### Basic Configuration File
```ruby
# config/initializers/rails_base_config.rb
RailsBase.configure do |config|
  config.mailer.from = '<user_name>'
  config.mailer.password = '<app_password>'
  config.mfa.twilio_sid = '<twilio_sid>'
  config.mfa.twilio_auth_token = '<twilio_auth_token>'
  config.mfa.twilio_from_number = '<twilio from number>'
end

```


## Controller Setup
When a new project starts, the controllers will be initialized like the following:
```ruby
# app/controllers/application_controller.rb
class ApplicationController < ActionController::Base
end
# BAD
```

We don't want our application controller initialized like this. We want it to looke like the following:
```ruby
# app/controllers/application_controller.rb
class ApplicationController < RailsBase::ApplicationController
end
# Good!!
```
This will inherit from [RailsBase::ApplicationController](https://github.com/matt-taylor/rails_base/blob/main/app/controllers/rails_base/application_controller.rb) where the controllers main lgoic is shared from.

## Routes Setup
In the main application routes folder, mount the the RailsBase Engine routes.

```ruby
# config/routes.rb
Rails.application.routes.draw do
  mount RailsBase::Engine => '/'
  #
  # The rest of your applications routes
  #
end
```

View the [Dummy Application routes](https://github.com/matt-taylor/rails_base/blob/main/test/dummy/config/routes.rb) for how the routes should look.


## Database Setup
RailsBase provides a [User Migration](https://github.com/matt-taylor/rails_base/blob/main/db/migrate/20210212175453_devise_create_rails_base_users.rb), [ShortLivedData Migration](https://github.com/matt-taylor/rails_base/blob/main/db/migrate/20210212190537_create_rails_base_short_lived_data.rb), [Secrets Migration](https://github.com/matt-taylor/rails_base/blob/main/db/migrate/20210212192645_create_rails_base_secrets.rb), and [AdminAction Migration](https://github.com/matt-taylor/rails_base/blob/main/db/migrate/20210406015744_create_rails_base_admin_actions.rb). These allow the basic functionality and must be run priort to booting a project with RailsBase for the first time.

In bash console ensure the following is run:
``` bash
bin/rails db:migrate
```


## Thats all their is!
At this point you should be able start your server and run the application. You can seed the DB with a basic User or create a user yourself by signing up!

```bash
bin/rails s
```