### Rails
```
bundle install (--local)
bundle exec rails db:environment:set RAILS_ENV=development db:drop
bundle exec rails db:create db:migrate db:seed
```

### Local Database
```
docker-compose up
```

### Heroku
```
heroku pg:reset DATABASE_URL --confirm rupert-api
heroku run bundle exec rails db:migrate db:seed
```