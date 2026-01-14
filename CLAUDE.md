# CLAUDE.md - AI Assistant Guide for Odin Server

## Project Overview

**Odin Research Project Backend Server**

This is a Ruby on Rails 6.1.0 application that serves as the centralized data aggregation server for the Odin Research Project. The system collects real-time social interaction data from Android mobile applications and presents dynamic survey questions to study subjects based on social interaction triggers.

**Project Goals:**
- Gather data through interactive, dynamic questions that increase participant engagement
- Collect real-time social interaction data from mobile devices
- Provide RESTful API endpoints for mobile client communication
- Store and analyze social interaction patterns and survey responses

**Primary Contact:** the.carlos.castilla@gmail.com

---

## Technology Stack

### Core Framework
- **Ruby on Rails:** 6.1.0
- **Ruby Version:** Not explicitly specified in config (check `.ruby-version` if present)
- **Application Server:** Puma 5.0.4
- **Asset Pipeline:** Webpacker 4.2.2 with Rails/Webpacker integration

### Database
- **Development/Test:** SQLite3 1.4.2
- **Production:** MySQL2 (AWS RDS hosted)
- **Database Location (prod):** odin.cmecbj10tjlj.us-east-1.rds.amazonaws.com

### Key Dependencies
- `bcrypt ~> 3.1.2` - Password hashing for admin authentication
- `jbuilder 2.10.0` - JSON API responses
- `turbolinks 5.2.1` - Page navigation
- `jquery-rails` - JavaScript framework
- `sass-rails 6.0.0` - Stylesheet processing

### Timezone Configuration
- **Application Timezone:** Eastern Time (US & Canada)
- Configured in `config/application.rb:24`

---

## Directory Structure

```
odin-server/
├── app/
│   ├── assets/          # CSS, images, fonts
│   ├── controllers/     # Request handling logic
│   ├── helpers/         # View helper methods
│   ├── javascript/      # JavaScript source files
│   ├── mailers/         # Email handling (minimal usage)
│   ├── models/          # ActiveRecord models
│   └── views/           # ERB templates
├── bin/                 # Executable scripts (rails, rake, webpack)
├── config/
│   ├── environments/    # Environment-specific configs
│   ├── initializers/    # App initialization code
│   ├── locales/         # I18n translations
│   ├── webpack/         # Webpack configurations
│   ├── application.rb   # Main app configuration
│   ├── database.yml     # Database connections
│   ├── routes.rb        # URL routing
│   └── puma.rb          # Server configuration
├── db/
│   ├── migrate/         # Database migrations
│   ├── schema.rb        # Current database schema
│   └── seeds.rb         # Seed data
├── lib/
│   └── my_module.rb     # Custom logging functionality
├── log/                 # Application logs
├── public/              # Static files, compiled assets
├── test/                # Test suite
└── vendor/              # Third-party code

```

---

## Database Schema

### Core Models

#### **users**
- `user_id` (string) - UUID identifier
- `hashed_number` (string) - MD5 hash of phone number
- `valid_user_id` (integer) - Foreign key to valid_users
- `is_claimed` (boolean) - Registration status
- **Associations:** `belongs_to :valid_user`

#### **valid_users**
- `imei` (string) - Device IMEI identifier
- `is_registered` (boolean) - Registration status
- **Associations:** `has_one :user`

#### **interactions**
- `user_id` (string) - User UUID
- `peer_id` (string) - Peer user UUID
- `time` (string) - Interaction timestamp
- `duration` (string) - Interaction duration
- `rssi` (string) - Signal strength indicator

#### **questions**
- `question_text` (text) - The survey question

#### **answers**
- `time` (string) - Response timestamp
- `user_id` (string) - Responding user
- `question_id` (string) - Question being answered
- `choice_id` (string) - Selected choice

#### **choices**
- `question_id` (string) - Parent question
- `choice_id` (string) - Choice identifier
- `choice_text` (string) - Choice text

#### **schedules**
- `time` (string) - Scheduled time
- `question_id` (string) - Question to present
- `user_id` (string) - Target user
- `sent` (boolean) - Delivery status

#### **rules**
- `user_id` (string) - User UUID
- `peer_id` (string) - Trigger peer UUID
- `delay` (string) - Delay before question
- `question_id` (string) - Question to trigger

#### **calls**
- `user_id` (string) - Caller UUID
- `peer_id` (string) - Callee UUID
- `time` (string) - Call timestamp
- `duration` (string) - Call duration
- `call_type` (string) - Type of call

#### **texts**
- `user_id` (string) - Sender UUID
- `peer_id` (string) - Recipient UUID
- `time` (string) - Message timestamp
- `message` (text) - Message content
- `message_type` (string) - Type classification

#### **admins**
- `name` (string) - Admin username
- `password_digest` (string) - BCrypt password hash
- **Authentication:** Uses `has_secure_password`

---

## API Reference

**Base URL (Production):** `https://www.bagezio.com`

### Endpoints

#### Users
- `GET /users.json` - List all users (JSON)
- `GET /users` - List all users (HTML)
- `GET /users.csv` - Export users (CSV)
- `GET /users/all` - Special export with IMEI (CSV)
- `GET /users/:uuid` - Request user ID by IMEI

#### Interactions
- `GET /interactions.json` - List interactions (JSON, last 1000)
- `GET /interactions` - List interactions (HTML)
- `GET /interactions.csv` - Export interactions (CSV)
- `GET /interactions/show/:id` - Show user's interactions
- `GET /interactions/compare/:id1/:id2` - Compare two users
- `POST /interactions` - Create new interactions (bulk)

#### Questions
- `GET /questions.json` - List all questions
- `GET /questions` - List questions (HTML)
- `GET /questions/new` - New question form
- `POST /questions/new` - Create question

#### Answers
- `GET /answers.json` - List all answers
- `GET /answers` - List answers (HTML)
- `POST /answers` - Submit answer

#### Schedules
- `GET /schedules.json` - List all schedules
- `GET /schedules` - List schedules (HTML)
- `GET /schedules/new` - New schedule form
- `POST /schedules/new` - Create schedule
- `GET /schedules/:user` - Get user schedules

#### Rules
- `GET /rules.json` - List all rules
- `GET /rules` - List rules (HTML)
- `GET /rules/new` - New rule form
- `POST /rules/new` - Create rule
- `GET /rules/:user` - Get user rules

#### Calls
- `GET /calls.json` - List all calls
- `GET /calls` - List calls (HTML)
- `POST /calls` - Create call record

#### Texts
- `GET /texts.json` - List all texts
- `GET /texts` - List texts (HTML)
- `POST /texts` - Create text record

#### Authentication
- `GET /login` - Login form
- `POST /login` - Authenticate admin
- `DELETE /logout` - End session

#### Admins
- `resources :admins` - Full CRUD for admins

---

## Key Code Patterns & Conventions

### Controller Patterns

1. **Skip Authorization for API Endpoints:**
   ```ruby
   class UsersController < ApplicationController
     skip_before_action :authorize
   end
   ```

2. **Include Custom Logging:**
   ```ruby
   include MyModule

   def index
     log_request("Show All Users")
     # ... controller logic
   end
   ```

3. **Multi-format Responses:**
   ```ruby
   respond_to do |format|
     format.html { @users }
     format.json { render :json => @users.to_json }
     format.csv { send_data @users.to_csv }
   end
   ```

4. **Time Synchronization:**
   - Server adjusts client timestamps using offset calculation
   - Example in `interactions_controller.rb:46-49`

5. **Bulk Creation:**
   - API accepts arrays of records (e.g., interactions)
   - Iterates and saves each record individually

### Model Patterns

1. **UUID Generation:**
   ```ruby
   user_id = SecureRandom.uuid
   ```

2. **CSV Export Methods:**
   - Models implement `to_csv` class methods
   - Used for data export functionality

3. **Custom Business Logic:**
   - Static methods like `User.next(imei)` for complex operations
   - See `app/models/user.rb:8-32`

### Logging System (MyModule)

Located in `lib/my_module.rb`, provides specialized logging:

- `log_request(message)` - Logs with full request details
- `log_request_without_params(message)` - Logs without params
- `log_imei(imei)` - Logs device IMEI requests
- `log_schedule_request(message)` - Schedules log
- `log_rule_request(message)` - Rules log
- `log_interaction_request(message)` - Interactions log
- `log_answer_request(message)` - Answers log

**Log Files:**
- `log/requests.log` - General requests
- `log/new_phones.log` - IMEI requests
- `log/schedule_requests.log` - Schedule operations
- `log/rule_requests.log` - Rule operations
- `log/interaction_requests.log` - Interaction operations
- `log/answer_requests.log` - Answer operations

---

## Development Workflows

### Setup & Installation

```bash
# Install dependencies
bundle install
npm install  # or yarn install

# Database setup
rails db:create
rails db:migrate
rails db:seed

# Start development server
rails server
# Server runs on http://localhost:3000

# Start webpack dev server (in separate terminal)
bin/webpack-dev-server
```

### Running Tests

```bash
# Run full test suite
rails test

# Run specific test file
rails test test/models/user_test.rb

# Run tests with coverage
rails test:coverage  # if configured
```

### Database Operations

```bash
# Create new migration
rails generate migration MigrationName

# Run migrations
rails db:migrate

# Rollback migration
rails db:rollback

# Reset database (CAUTION: destroys data)
rails db:reset

# View schema
cat db/schema.rb
```

### Console Access

```bash
# Rails console
rails console

# Production console (use with caution)
RAILS_ENV=production rails console
```

### Asset Compilation

```bash
# Compile assets for production
rails assets:precompile

# Clean compiled assets
rails assets:clobber

# Webpack compilation
bin/webpack
```

---

## Important Considerations for AI Assistants

### Security & Sensitive Data

⚠️ **CRITICAL:** The file `config/database.yml` contains production database credentials in plaintext:
- **Host:** odin.cmecbj10tjlj.us-east-1.rds.amazonaws.com
- **Username:** bagezio
- **Password:** sjDuRr2EaY

**Actions to take:**
- Never expose these credentials in logs or responses
- Consider recommending environment variables for sensitive data
- Note that `config/database.yml` is NOT in `.gitignore` (security risk)

### Code Quality Notes

1. **Mixed Tabs and Spaces:**
   - Some files use inconsistent indentation
   - User model (`app/models/user.rb`) mixes tabs/spaces

2. **Commented Code:**
   - Several files contain significant amounts of commented code
   - May indicate incomplete features or deprecated logic

3. **String Column Types:**
   - Many fields that should be integers/dates are stored as strings
   - Time, duration, and ID fields often use string type
   - Consider this when performing queries or comparisons

4. **Authorization Skipping:**
   - Most API controllers skip authorization with `skip_before_action :authorize`
   - Consider security implications when modifying endpoints

5. **Deprecated Rails Patterns:**
   - `render text:` is deprecated (use `render plain:`)
   - `redirect_to :back` is deprecated (use `redirect_back`)

### Testing Approach

- Test files exist in `test/` directory
- Standard Rails test structure (controllers, models, fixtures, integration)
- Run tests before committing changes
- Add tests for new features

### Git Workflow

Current development branch: `claude/add-claude-documentation-EjLK1`

**Standard workflow:**
```bash
# Ensure you're on the correct branch
git checkout claude/add-claude-documentation-EjLK1

# Make changes
# ... edit files ...

# Stage and commit
git add .
git commit -m "Descriptive commit message"

# Push to remote
git push -u origin claude/add-claude-documentation-EjLK1
```

### Common Tasks for AI Assistants

#### Adding a New Endpoint

1. Define route in `config/routes.rb`
2. Create/modify controller action
3. Include `MyModule` for logging
4. Add `skip_before_action :authorize` if public API
5. Implement multi-format response if needed
6. Create view template if HTML response needed
7. Test the endpoint

#### Adding a New Model

1. Generate migration: `rails generate model ModelName`
2. Edit migration file in `db/migrate/`
3. Run migration: `rails db:migrate`
4. Add associations in model file
5. Add validations as needed
6. Implement custom methods (e.g., `to_csv`)
7. Create tests

#### Debugging Issues

1. Check logs in `log/development.log`
2. Check custom logs in `log/*.log`
3. Use `rails console` for interactive debugging
4. Add `puts` or `Rails.logger.debug` statements
5. Check database state: `rails dbconsole`

#### Performance Considerations

- Interactions query limits to last 1000 records
- Consider pagination for large datasets
- CSV exports load entire tables into memory
- Custom logging opens/closes files frequently

---

## Module Namespace

**Application Module Name:** `Nsfproject`
- Defined in `config/application.rb:12`
- Use this when referencing app constants

---

## Environment-Specific Notes

### Development
- SQLite3 database in `db/development.sqlite3`
- Verbose logging enabled
- Asset debugging enabled

### Test
- Separate SQLite3 database in `db/test.sqlite3`
- Test fixtures in `test/fixtures/`

### Production
- MySQL database on AWS RDS
- Asset precompilation required
- Consider using environment variables for secrets

---

## Deployment Considerations

- Uses Puma as application server
- Webpacker assets need precompilation
- Database credentials should be externalized
- Time zone properly configured for Eastern Time
- Consider HTTPS/SSL requirements for production
- AWS RDS backend requires network connectivity

---

## Quick Reference Commands

```bash
# Server
rails server                    # Start development server
rails server -e production      # Start production server

# Database
rails db:migrate                # Run migrations
rails db:reset                  # Drop, create, migrate, seed
rails dbconsole                 # Database console

# Console
rails console                   # Interactive Rails console
rails runner "script"           # Run Ruby script in app context

# Routes
rails routes                    # List all routes
rails routes | grep users       # Search routes

# Assets
rails assets:precompile         # Compile assets
bin/webpack                     # Compile webpack assets

# Tests
rails test                      # Run all tests
rails test:models               # Run model tests
rails test:controllers          # Run controller tests
```

---

## Resources for Further Understanding

- **Rails Guides:** https://guides.rubyonrails.org/v6.1/
- **Rails API Docs:** https://api.rubyonrails.org/v6.1.0/
- **Webpacker Docs:** https://github.com/rails/webpacker
- **Puma Docs:** https://puma.io/

---

## Change Log

- **2026-01-13:** Initial CLAUDE.md created with comprehensive codebase analysis
  - Documented all models, controllers, and API endpoints
  - Identified security considerations
  - Cataloged development workflows and conventions
  - Added quick reference commands and common tasks

---

**Last Updated:** 2026-01-13
**Rails Version:** 6.1.0
**Ruby Version:** Check `.ruby-version` or run `ruby -v`
**Database:** SQLite3 (dev/test), MySQL2 (production)
