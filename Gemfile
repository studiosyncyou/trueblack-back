source "https://rubygems.org"

ruby "3.4.1"

# Core Rails gems
gem "rails", "~> 8.1.1"
gem "pg", "~> 1.1"
gem "puma", ">= 5.0"

# GraphQL
gem "graphql", "~> 2.3"

# Authentication
gem "bcrypt", "~> 3.1.21"
gem "jwt"

# CORS (Cross-Origin Resource Sharing for React Native)
gem "rack-cors"

# Reduces boot times through caching
gem "bootsnap", require: false

# Windows does not include zoneinfo files
gem "tzinfo-data", platforms: %i[ windows jruby ]

# Kamal for deployment (Rails 8 default)
gem "kamal", require: false

# Thruster for HTTP/2 (Rails 8 default)
gem "thruster", require: false

group :development, :test do
  # Debug gem for debugging
  gem "debug", platforms: %i[ mri windows x64_mingw ]
end

group :development do
  # Add GraphiQL for testing GraphQL queries in browser
  gem "graphiql-rails"
end