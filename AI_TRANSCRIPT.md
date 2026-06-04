# AI Workflow Transcript — Redmine API Key Expiration

_Tool: Claude Code. Cleaned export from the session JSONL: format converted for readability, content unedited. Assistant thinking, system reminders and verbose file-read dumps trimmed; dialogue, tool actions and key outputs kept._


---

### 👤 User

Привет брателло. Тут несколько задач https://www.redmine.org/issues/43881: scopes, token expiration,
rate limiting. По ссылке я насчитал около 6 отдельных задач, но по текущему скоупу
надо фокусироваться на одном из: scopes, token expiration,
rate limiting. Надо уложиться за ~2 часа, поэтому беру одну. Прошёлся по
всем трём и думаю взять token expiration: у Redmine уже есть Token модель,
насколько понимаю autologin-токены уже экспайрятся по настройке, а API-ключ создаётся один раз и без
expire, проблема чувствительная по безопасности. Плюс изменений по проекту
должно быть немного. Scopes размазаны по всем роутам, я думаю будет тяжело тестировать end-to-end.
Rate limiting, тут надо выяснить как
это в Rails обычно делают? Также надо будете выяснить на какие роуты надо вешать rate limiting. Может затронуть тоже много роутов.
Давай чекнем все эти моменты, упуская я что-то?


### 🤖 Assistant

Привет! Давай разберёмся по делу. Сначала посмотрю на текущее устройство токенов в Redmine, чтобы проверить твои предположения, а параллельно гляну на сам тикет.


🔧 **ToolSearch** `{"query": "select:WebFetch", "max_results": 1}`


🔧 **Bash** — Find and show Token model
```bash
find . -path ./test -prune -o -name '*.rb' -print | xargs grep -l "class Token" 2>/dev/null | head; echo "---TOKEN MODEL---"; cat app/models/token.rb 2>/dev/null
```

<sub>↳ result:</sub>
```
./app/models/token.rb
./lib/redmine/search.rb
./vendor/bundle/ruby/3.2.0/gems/netrc-0.11.0/lib/netrc.rb
./vendor/bundle/ruby/3.2.0/gems/crass-1.0.6/lib/crass/tokenizer.rb
./vendor/bundle/ruby/3.2.0/gems/crass-1.0.6/lib/crass/token-scanner.rb
./vendor/bundle/ruby/3.2.0/gems/jwt-3.2.0/lib/jwt/token.rb
./vendor/bundle/ruby/3.2.0/gems/rouge-4.7.0/lib/rouge/token.rb
./vendor/bundle/ruby/3.2.0/gems/prism-1.9.0/lib/prism/lex_compat.rb
./vendor/bundle/ruby/3.2.0/gems/prism-1.9.0/lib/prism/parse_result.rb
./vendor/bundle/ruby/3.2.0/gems/doorkeeper-5.8.2/app/controllers/doorkeeper/token_info_controller.rb
---TOKEN MODEL---
# frozen_string_literal: true

# Redmine - project management software
... (145 more lines truncated)
```


### 🤖 Assistant

Твоё понимание Token-модели верное. Теперь гляну на сам тикет и как используется API-ключ в аутентификации.


🔧 **WebFetch** `{"url": "https://www.redmine.org/issues/43881", "prompt": "List all the sub-tasks, proposals and discussion points mentioned in this issue. Focus on: scopes, token expiration, rate limiting. What exac…`


🔧 **Bash** — Inspect API key usage and auth flow
```bash
echo "=== api_key usage in User model ==="; grep -n "api_key\|api_token\|generate_api" app/models/user.rb; echo; echo "=== api auth in controllers ==="; grep -rn "api_key\|find_active_user(:api\|Token.find" app/controllers/application_controller.rb lib/ | head -40
```

<sub>↳ result:</sub>
```
=== api_key usage in User model ===
102:  has_one :api_token, lambda {where "#{table.name}.action='api'"}, :class_name => 'Token'
443:  def api_key
444:    if api_token.nil?
445:      create_api_token(:action => 'api')
447:    api_token.value
553:  def self.find_by_api_key(key)

=== api auth in controllers ===
app/controllers/application_controller.rb:131:      if (key = api_key_from_request)
app/controllers/application_controller.rb:133:        user = User.find_by_api_key(key)
app/controllers/application_controller.rb:152:          user ||= User.find_by_api_key(username)
app/controllers/application_controller.rb:728:  def api_key_from_request
lib/redmine/twofa/base.rb:113:        user_from_code = Token.find_active_user('twofa_backup_code', code)
```

<sub>↳ result:</sub>
```
# Issue #43881 Analysis: API Authentication Strengthening

## Main Proposals

### 1. **Personal Access Tokens**
Request for multiple named tokens per user with mandatory expiration dates, hashed storage (SHA256), last-used tracking, and a management UI in user accounts and admin panels. Backward compatibility with existing API keys is maintained during transition.

### 2. **Scoped Permissions Per Token**
Each token should be "restricted to specific permissions" (read-only, specific trackers, time logging). The proposal suggests reusing the OAuth2 scope mechanism already in Doorkeeper and optionally limiting tokens to particular projects.

### 3. **Rate Limiting**
Implement request limits "per token" and potentially per IP/endpoint, returning HTTP 429 responses when exceeded. Specific thresholds are not defined in this issue.

### 4. **Structured API Audit Logging**
... (17 more lines truncated)
```


📖 **Read** `/home/almaz/self/taxdome_home/redmine/app/models/user.rb`

<sub>↳ result:</sub>
```
440	  end
441	
442	  # Return user's API key (a 40 chars long string), used to access the API
443	  def api_key
444	    if api_token.nil?
445	      create_api_token(:action => 'api')
446	    end
447	    api_token.value
448	  end
449	
450	  # Generates a new session token and returns its value
451	  def generate_session_token
452	    token = Token.create!(:user_id => id, :action => 'session')
453	    token.value
... (21 more lines truncated)
```


📖 **Read** `/home/almaz/self/taxdome_home/redmine/app/controllers/application_controller.rb`

<sub>↳ result:</sub>
```
120	          rescue
121	            nil
122	          end
123	      elsif autologin_user = try_to_autologin
124	        user = autologin_user
125	      elsif params[:format] == 'atom' && params[:key] && request.get? && accept_atom_auth?
126	        # ATOM key authentication does not start a session
127	        user = User.find_by_atom_key(params[:key])
128	      end
129	    end
130	    if user.nil? && Setting.rest_api_enabled? && accept_api_auth?
131	      if (key = api_key_from_request)
132	        # Use API key
133	        user = User.find_by_api_key(key)
... (46 more lines truncated)
```


📖 **Read** `/home/almaz/self/taxdome_home/redmine/app/models/user.rb`

<sub>↳ result:</sub>
```
553	  def self.find_by_api_key(key)
554	    Token.find_active_user('api', key)
555	  end
556	
557	  # Makes find_by_mail case-insensitive
558	  def self.find_by_mail(mail)
559	    having_mail(mail).first
560	  end
561	
562	  # Returns true if the default admin account can no longer be used
563	  def self.default_admin_account_changed?
564	    !User.active.find_by_login("admin").try(:check_password?, "admin")
565	  end
566	
... (6 more lines truncated)
```


📖 **Read** `/home/almaz/self/taxdome_home/redmine/app/controllers/application_controller.rb`

<sub>↳ result:</sub>
```
179	  def try_to_autologin
180	    if cookies[autologin_cookie_name] && Setting.autologin?
181	      # auto-login feature starts a new session
182	      user = User.try_to_autologin(cookies[autologin_cookie_name])
183	      if user
184	        reset_session
185	        start_user_session(user)
186	      end
187	      user
188	    end
189	  end
190	
191	  # Sets the logged in user
192	  def logged_user=(user)
... (16 more lines truncated)
```


🔧 **Bash** — Find where token expiry is enforced
```bash
cd /home/almaz/self/taxdome_home/redmine; echo "=== where validity/expired checked at auth ==="; grep -rn "find_active_user\|expired?\|destroy_expired\|invalid_when_created_before" app/ lib/ | grep -v test; echo; echo "=== destroy_expired callers (rake/cron) ==="; grep -rn "destroy_expired" lib/tasks/ extra/ 2>/dev/null
```

<sub>↳ result:</sub>
```
=== where validity/expired checked at auth ===
app/models/user.rb:256:    user = Token.find_active_user('autologin', key, Setting.autologin.to_i)
app/models/user.rb:357:  def password_expired?
app/models/user.rb:368:    (must_change_passwd? || password_expired?) && change_password_allowed?
app/models/user.rb:550:    Token.find_active_user('feeds', key)
app/models/user.rb:554:    Token.find_active_user('api', key)
app/models/token.rb:52:  def expired?
app/models/token.rb:53:    validity_time = self.class.invalid_when_created_before(action)
app/models/token.rb:61:  def self.invalid_when_created_before(action = nil)
app/models/token.rb:75:  def self.destroy_expired
app/models/token.rb:79:    condition = t[:action].not_in(self.actions.keys).and(t[:created_on].lt(invalid_when_created_before))
app/models/token.rb:82:      validity_time = invalid_when_created_before(action)
app/models/token.rb:96:  def self.find_active_user(action, key, validity_days=nil)
app/controllers/account_controller.rb:64:      elsif @token.expired?
... (9 more lines truncated)
```


### 🤖 Assistant

Разобрался. Твои предположения в целом верны, но есть один важный нюанс, который ты, похоже, упускаешь. Давай по порядку.

## Подтверждение по Token-модели

Всё так:
- `Token` — единая модель с `action`, у каждого экшена свои `max_instances` и `validity_time` (`app/models/token.rb:38-44`).
- API: `add_action :api, max_instances: 1, validity_time: nil` — **не экспайрится вообще**.
- API-ключ создаётся лениво один раз (`User#api_key`, `user.rb:443`) и живёт вечно.
- Autologin **экспайрится по настройке** `Setting.autologin`.

## ⚠️ Нюанс, который ты упускаешь (самый важный)

Экспирация в Redmine enforce-ится в **двух разных местах**, и для API одного `validity_time` будет недостаточно:

1. **`destroy_expired`** (`token.rb:75`) — чистилка, запускается только из rake-таски (`lib/tasks/redmine.rake:39`), т.е. по крону. Использует `validity_time` из конфига экшена.
2. **Auth-time проверка** — а вот здесь сюрприз. Autologin проверяется так:
   ```ruby
   Token.find_active_user('autologin', key, Setting.autologin.to_i)  # user.rb:256
   ```
   Третий аргумент `validity_days` передаётся **явно**, и именно он проверяется в `find_token`: `token.created_on > validity_days.days.ago` (`token.rb:127`).
   
   А `find_token` **вообще не смотрит на `validity_time` из конфига экшена и не вызывает `expired?`**.

API же зовётся без этого аргумента:
```ruby
Token.find_active_user('api', key)  # user.rb:554 — validity_days = nil
```

**Вывод:** если ты просто пропишешь `validity_time` в `add_action :api` — токены будут *удаляться* кроном, но между запусками крона «протухший» токен всё ещё пустит в API. Чтобы реально отбивать на auth-time, надо либо передавать `validity_days` в `find_active_user('api', ...)`, либо научить `find_token` проверять `expired?`. Это и есть ядро задачи, а не строчка в конфиге.

## Вердикт по трём вариантам

**Token expiration — да, правильный выбор.** Самый локализованный, тестируется юнит-тестами на `Token`/`User.find_by_api_key` + интеграционный на auth. Затрагивает: `Setting` (новая настройка), `settings.yml`, вьюху админки настроек, `find_token`/`find_active_user`, и точку вызова для API.

**Scopes — согласен, тяжело.** Issue предлагает переиспользовать Doorkeeper scopes, но API-key auth (`user.rb:554`) идёт **в обход Doorkeeper** (Doorkeeper — отдельная ветка в `application_controller.rb:134`). Значит нужна своя модель скоупов + enforcement в каждом контроллере. E2E-тестирование размазано. Не на 2 часа.

**Rate limiting — согласен, мутно.** Стандарт в Rails — гем `rack-attack` (Rails 8 имеет встроенный `rate_limit`, но Redmine 6.1 на Rails 7.2 — встроенного нет). Добавление зависимости в ядро Redmine + конфиг cache store + выбор роутов/порогов — много решений и недетерминированные тесты. Не на 2 часа.

## Что ещё стоит учесть для token expiration

1. **Backward compatibility.** Сейчас существующие ключи бессрочны. Если включить экспирацию по `created_on`, старые ключи могут разом протухнуть. Дефолт настройки лучше «0 = без срока» (как `Setting.autologin` поддерживает «отключено»).
2. **Регенерация.** В My account уже есть «Reset API key» (`my_controller`), так что путь восстановления у юзера есть — отдельно делать не надо.
3. **Атом/feeds-ключ** — тоже `validity_time: nil`. Можно ограничиться только API, но стоит решить осознанно (issue упоминает оба — см. #43938).
4. **Это минимальный срез.** Полный пропозал в issue (#1 «Personal Access Tokens») — это несколько именованных токенов на юзера с индивидуальными датами, SHA256-хранением, UI и DB-миграцией. Это НЕ на 2 часа. Тебе нужен глобально-настраиваемый срок жизни по образцу autologin, без миграции.

---

Хочешь, набросаю конкретный план реализации (минимальный срез по образцу autologin) — какие файлы, какая настройка, где enforce-ить и какие тесты? Могу через план-режим, чтобы согласовать до кода.


---

### 👤 User

окс, значит будем делать api key expiration. Давай копнем глубже, как он устроен Token и API key сейчас. Но в целом да, думаю будем делать по образцу autologin чтоб был fit по codebase. Давай составим план


### 🤖 Assistant

Хорошо. Давай копну глубже — autologin как образец (настройка, вьюха, enforcement), полный путь аутентификации API-ключа, и существующие тесты. Потом составлю план.


🔧 **Bash** — Inspect settings.yml and autologin usages
```bash
cd /home/almaz/self/taxdome_home/redmine
echo "===== settings.yml: autologin & rest_api block ====="
grep -n "autologin\|rest_api\|^login_required\|session_lifetime\|session_timeout" config/settings.yml
echo
echo "===== Setting.autologin usages ====="
grep -rn "Setting.autologin\|setting_autologin\|Setting.rest_api" app/ lib/ | grep -v test
echo
echo "===== admin settings view (authentication tab) ====="
ls app/views/settings/

```

<sub>↳ result:</sub>
```
===== settings.yml: autologin & rest_api block =====
29:login_required:
67:session_lifetime:
72:session_timeout:
165:# autologin duration in days
166:# 0 means autologin is disabled
167:autologin:
333:rest_api_enabled:

===== Setting.autologin usages =====
app/models/user.rb:256:    user = Token.find_active_user('autologin', key, Setting.autologin.to_i)
app/models/token.rb:40:  add_action :autologin, max_instances: 10, validity_time: Proc.new {Setting.autologin.to_i.days}
app/views/my/_sidebar.html.erb:21:<% if Setting.rest_api_enabled? %>
app/views/my/account.html.erb:4:<%= link_to(sprite_icon('apps', l('label_oauth_authorized_application_plural')), oauth_authorized_applications_path, :class => 'icon icon-applications') if Setting.rest_api_enabled? %>
... (22 more lines truncated)
```


📖 **Read** `/home/almaz/self/taxdome_home/redmine/config/settings.yml`

<sub>↳ result:</sub>
```
160	commit_logtime_enabled:
161	  default: 0
162	commit_logtime_activity_id:
163	  format: int
164	  default: 0
165	# autologin duration in days
166	# 0 means autologin is disabled
167	autologin:
168	  format: int
169	  default: 0
170	# date format
171	date_format:
172	  default: ''
173	time_format:
... (1 more lines truncated)
```


📖 **Read** `/home/almaz/self/taxdome_home/redmine/config/settings.yml`

<sub>↳ result:</sub>
```
330	  default: 'identicon'
331	start_of_week:
332	  default: ''
333	rest_api_enabled:
334	  default: 0
335	  security_notifications: 1
336	jsonp_enabled:
337	  default: 0
338	  security_notifications: 1
339	default_notification_option:
```


📖 **Read** `/home/almaz/self/taxdome_home/redmine/app/views/settings/_authentication.html.erb`

<sub>↳ result:</sub>
```
1	<%= form_tag({:action => 'edit', :tab => 'authentication'}) do %>
2	
3	<div class="box tabular settings">
4	<p><%= setting_select :login_required, [[l(:label_login_required_yes), "1"],
5	                                        [l(:label_login_required_no), "0"]] %>
6	  <em class="info"><%= t(:text_login_required_html, anonymous_role_path: edit_role_path(Role.anonymous)) %></em>
7	</p>
8	
9	<p><%= setting_select :autologin, [[l(:label_disabled), 0]] + [1, 7, 30, 365].collect{|days| [l('datetime.distance_in_words.x_days', :count => days), days.to_s]} %></p>
10	
11	<p><%= setting_select :self_registration, [[l(:label_disabled), "0"],
12	                                           [l(:label_registration_activation_by_email), "1"],
13	                                           [l(:label_registration_manual_activation), "2"],
14	                                           [l(:label_registration_automatic_activation), "3"]],
... (45 more lines truncated)
```


### 🤖 Assistant

`password_max_age` — отличный близкий образец (срок жизни в днях с «0 = disabled»). Гляну как он enforce-ится, и существующие тесты на экспирацию токенов.


🔧 **Bash** — Inspect password_max_age enforcement, api settings tab, tests
```bash
cd /home/almaz/self/taxdome_home/redmine
echo "===== password_max_age / password_expired? ====="
grep -rn "password_max_age\|password_expired?\|passwd_changed_on" app/models/user.rb
echo
echo "===== _api.html.erb (REST API settings tab) ====="
cat app/views/settings/_api.html.erb
echo
echo "===== existing token expiration tests ====="
grep -rn "expired\|validity_time\|find_active_user\|find_by_api_key" test/unit/token_test.rb test/unit/user_test.rb 2>/dev/null | head -40
```

<sub>↳ result:</sub>
```
===== password_max_age / password_expired? =====
app/models/user.rb:348:    self.passwd_changed_on = Time.now.change(:usec => 0)
app/models/user.rb:357:  def password_expired?
app/models/user.rb:358:    period = Setting.password_max_age.to_i
app/models/user.rb:362:      changed_on = self.passwd_changed_on || Time.at(0)
app/models/user.rb:368:    (must_change_passwd? || password_expired?) && change_password_allowed?

===== _api.html.erb (REST API settings tab) =====
<%= form_tag({:action => 'edit', :tab => 'api'}) do %>

<div class="box tabular settings">
<p><%= setting_check_box :rest_api_enabled %></p>

<p><%= setting_check_box :jsonp_enabled %></p>
... (24 more lines truncated)
```


📖 **Read** `/home/almaz/self/taxdome_home/redmine/app/models/user.rb`

<sub>↳ result:</sub>
```
355	
356	  # Returns true if the user password has expired
357	  def password_expired?
358	    period = Setting.password_max_age.to_i
359	    if period.zero?
360	      false
361	    else
362	      changed_on = self.passwd_changed_on || Time.at(0)
363	      changed_on < period.days.ago
364	    end
365	  end
366	
367	  def must_change_password?
368	    (must_change_passwd? || password_expired?) && change_password_allowed?
```


📖 **Read** `/home/almaz/self/taxdome_home/redmine/test/unit/token_test.rb`

<sub>↳ result:</sub>
```
55	    end
56	  end
57	
58	  def test_destroy_expired_should_not_destroy_session_feeds_and_api_tokens
59	    Token.delete_all
60	
61	    Token.create!(:user_id => 1, :action => 'api', :created_on => 7.days.ago)
62	    Token.create!(:user_id => 1, :action => 'feeds', :created_on => 7.days.ago)
63	    Token.create!(:user_id => 1, :action => 'session', :created_on => 7.days.ago)
64	
65	    assert_no_difference 'Token.count' do
66	      assert_equal 0, Token.destroy_expired
67	    end
68	  end
... (73 more lines truncated)
```


### 🤖 Assistant

Почти всё ясно. Последние детали: i18n-ключ для настройки и как показывается API-ключ в My account (для опционального UX).


🔧 **Bash** — Inspect i18n keys and My account api key UI
```bash
cd /home/almaz/self/taxdome_home/redmine
echo "===== en.yml: setting_password_max_age & nearby setting keys ====="
grep -n "setting_password_max_age\|setting_autologin\|setting_rest_api_enabled\|label_disabled:" config/locales/en.yml
echo
echo "===== My account: api key display & reset ====="
grep -rn "api_key\|api-access-key\|reset_api_key\|atom" app/views/my/account.html.erb
echo
echo "===== my_controller reset key actions ====="
grep -n "def .*key\|api\|atom" app/controllers/my_controller.rb | head
```

<sub>↳ result:</sub>
```
===== en.yml: setting_password_max_age & nearby setting keys =====
453:  setting_autologin: Autologin
481:  setting_password_max_age: Require password change after
492:  setting_rest_api_enabled: Enable REST web service
927:  label_disabled: disabled

===== My account: api key display & reset =====

===== my_controller reset key actions =====
26:  accept_api_auth :account
29:  require_sudo_mode :reset_atom_key, :reset_api_key, :show_api_key, :destroy
63:          format.api  {render_api_ok}
69:          format.api  {render_validation_errors(@user)}
122:  def reset_atom_key
... (5 more lines truncated)
```


🔧 **Bash** — Inspect api key controller actions and views
```bash
cd /home/almaz/self/taxdome_home/redmine
echo "===== my_controller show/reset api key ====="; sed -n '120,160p' app/controllers/my_controller.rb
echo "===== where api key shown in sidebar/account ====="; grep -rn "api_key\|show_api_key\|reset_api_key\|api-access" app/views/my/
```

<sub>↳ result:</sub>
```
===== my_controller show/reset api key =====

  # Create a new feeds key
  def reset_atom_key
    if request.post?
      if User.current.atom_token
        User.current.atom_token.destroy
        User.current.reload
      end
      User.current.atom_key
      flash[:notice] = l(:notice_feeds_access_key_reseted)
    end
    redirect_to my_account_path
  end
... (37 more lines truncated)
```


📖 **Read** `/home/almaz/self/taxdome_home/redmine/app/views/my/_sidebar.html.erb`

<sub>↳ result:</sub>
```
21	<% if Setting.rest_api_enabled? %>
22	<h4><%= l(:label_api_access_key) %></h4>
23	<div data-controller="api-key-copy">
24	  <div class="api-key-actions">
25	    <%= link_to l(:button_show), my_api_key_path, :remote => true %>
26	    <a class="copy-api-key-link icon icon-only"
27	       title="<%= l(:button_copy) %>"
28	       aria-label="<%= l(:button_copy) %>"
29	       href="#"
30	       role="button"
31	       tabindex="0"
32	       style="display: none;"
33	       data-action="click->api-key-copy#copy">
34	      <%= sprite_icon('copy') %>
... (14 more lines truncated)
```


### 🤖 Assistant

Отлично, теперь картина полная. Вот что я выяснил дополнительно:

- **Близкий образец есть прямо в коде:** `password_max_age` (`user.rb:357`) и `autologin` — оба «срок в днях, 0 = выключено», оба через `setting_select` с пресетами дней.
- **Sidebar уже показывает** «API access key created N days ago» (`my/_sidebar.html.erb:41`) и кнопку Reset → точка для UX-доработки есть.
- **Reset API-ключа уже работает** (`my_controller#reset_api_key`) → путь восстановления после протухания готов.
- **Дефолт `rest_api_enabled: 0`**, настройки REST API живут в табе `_api.html.erb`.

Один тонкий момент в дизайне, который надо проговорить: **0-guard**. У autologin `validity_time: Proc.new {Setting.autologin.to_i.days}` — когда `0`, это `0.days`, что *truthy*, и `invalid_when_created_before` вернёт `Time.now` → формально «всё протухло». У autologin это не стреляет, потому что при выключенной фиче токены просто не создаются. **API-токены же существуют всегда** (создаются при первом обращении к `api_key`), поэтому для API Proc обязан возвращать `nil` при 0, иначе при выключенной настройке мы заблокируем вообще все ключи.

---

# План: API key expiration (по образцу autologin/password_max_age)

## Дизайн
Новая глобальная настройка `rest_api_key_max_age` (дни, `0` = бессрочно, дефолт `0` → полная обратная совместимость). Срок считается от `Token#created_on`. Enforce в двух местах — ровно как у autologin:
1. **Auth-time** (отбивать протухший ключ на каждом запросе) — `User.find_by_api_key`.
2. **Cleanup** (крон-чистка) — `Token.destroy_expired` через `validity_time` экшена `:api`.

## Изменения по файлам

**1. `config/settings.yml`** — новая настройка рядом с `rest_api_enabled`:
```yaml
rest_api_key_max_age:
  format: int
  default: 0
```

**2. `app/models/token.rb`** (`add_action :api`) — с 0-guard:
```ruby
add_action :api, max_instances: 1,
  validity_time: Proc.new { (n = Setting.rest_api_key_max_age.to_i) > 0 ? n.days : nil }
```

**3. `app/models/user.rb`** (`find_by_api_key`) — enforcement на auth-time с 0-guard:
```ruby
def self.find_by_api_key(key)
  max_age = Setting.rest_api_key_max_age.to_i
  Token.find_active_user('api', key, max_age > 0 ? max_age : nil)
end
```
*(`find_token` уже умеет `created_on > validity_days.days.ago` — `token.rb:127`, ничего в нём менять не надо.)*

**4. `app/views/settings/_api.html.erb`** — селект как у `password_max_age`:
```erb
<p><%= setting_select :rest_api_key_max_age,
      [[l(:label_disabled), 0]] +
      [7, 30, 60, 90, 180, 365].collect{|d| [l('datetime.distance_in_words.x_days', :count => d), d.to_s]} %>
  <em class="info"><%= l(:text_rest_api_key_max_age_info) %></em></p>
```

**5. `config/locales/en.yml`** — `setting_rest_api_key_max_age` + hint-текст (про «0 = без срока» и что отсчёт идёт от даты создания ключа). Только en — остальные локали добивают переводчики (так принято в Redmine).

**6. (Опционально, UX) `app/views/my/_sidebar.html.erb`** — показывать дату/факт истечения рядом с «created N days ago», если настройка включена.

## Тесты
- `test/unit/token_test.rb`:
  - existing `test_destroy_expired_should_not_destroy_...api_tokens` остаётся зелёным (дефолт 0 → `validity_time` nil).
  - новый: при `Setting.rest_api_key_max_age = "30"` старый api-токен удаляется через `destroy_expired`.
- `test/unit/user_test.rb` (`find_by_api_key`):
  - при включённой настройке протухший ключ → `nil`; свежий → user.
  - при `0` бессрочный старый ключ → user (регрессия на обратную совместимость).
- (опц.) integration-тест: запрос с протухшим ключом → `401`.

## Что осознанно НЕ делаем (вне 2ч-скоупа)
- Per-token индивидуальные даты, несколько именованных токенов, SHA256-хранение (это большой пропозал «Personal Access Tokens» из issue, требует миграции БД).
- Atom/feeds-ключ — оставляем `validity_time: nil` (можно добавить позже тем же паттерном).

## Ops-нюанс для описания в hint
Включение настройки **ретроактивно** инвалидирует ключи старше N дней (отсчёт от `created_on`) — это и есть желаемое поведение безопасности, но в hint напишем явно, чтобы не было сюрпризом.

---

Один вопрос по дизайну, прежде чем кодить:


🔧 **AskUserQuestion** `{"questions": [{"question": "Где enforce-ить экспирацию на auth-time?", "header": "Enforcement", "multiSelect": false, "options": [{"label": "В find_by_api_key (как autologin)", "description": "Переда…`

<sub>↳ result:</sub>
```
Your questions have been answered: "Где enforce-ить экспирацию на auth-time?"="Да давай двигаться с 1 варинатом (find_by_api_key (как autologin). Должно быть по изменением минимально. Момент с 0-gard тоже норм, у autologin тоже самое насколько понимаю. Можешь фиксировать план.", "Делать ли опциональную UX-доработку в My account (показ срока/факта истечения ключа)?"="Вариант 2, только бэкенд + настройка + тесты.". You can now continue with these answers in mind.
```


### 🤖 Assistant

Принято: enforce в `find_by_api_key` (autologin-паттерн), без UX в My account — только бэкенд + настройка + тесты. Фиксирую план и приступаю.

Сначала ветка (сейчас detached HEAD на теге 6.1.2):


🔧 **Bash** — Create feature branch
```bash
git checkout -b feature/api-key-expiration 2>&1 | tail -2 && git branch --show-current
```

<sub>↳ result:</sub>
```
Switched to a new branch 'feature/api-key-expiration'
feature/api-key-expiration
```


### 🤖 Assistant

Теперь правки. Начну с настройки в `settings.yml`:


✏️ **Edit** `/home/almaz/self/taxdome_home/redmine/config/settings.yml`

<sub>↳ result:</sub>
```
The file /home/almaz/self/taxdome_home/redmine/config/settings.yml has been updated successfully. (file state is current in your context — no need to Read it back)
```


✏️ **Edit** `/home/almaz/self/taxdome_home/redmine/app/models/token.rb`

<sub>↳ result:</sub>
```
<tool_use_error>File has not been read yet. Read it first before writing to it.</tool_use_error>
```


✏️ **Edit** `/home/almaz/self/taxdome_home/redmine/app/models/user.rb`

<sub>↳ result:</sub>
```
The file /home/almaz/self/taxdome_home/redmine/app/models/user.rb has been updated successfully. (file state is current in your context — no need to Read it back)
```


📖 **Read** `/home/almaz/self/taxdome_home/redmine/app/models/token.rb`

<sub>↳ result:</sub>
```
38	
39	  add_action :api,       max_instances: 1,  validity_time: nil
40	  add_action :autologin, max_instances: 10, validity_time: Proc.new {Setting.autologin.to_i.days}
41	  add_action :feeds,     max_instances: 1,  validity_time: nil
42	  add_action :recovery,  max_instances: 1,  validity_time: Proc.new {Token.validity_time}
43	  add_action :register,  max_instances: 1,  validity_time: Proc.new {Token.validity_time}
44	  add_action :session,   max_instances: 10, validity_time: nil
45	  add_action :twofa_backup_code, max_instances: 10, validity_time: nil
```


✏️ **Edit** `/home/almaz/self/taxdome_home/redmine/app/models/token.rb`

<sub>↳ result:</sub>
```
The file /home/almaz/self/taxdome_home/redmine/app/models/token.rb has been updated successfully. (file state is current in your context — no need to Read it back)
```


### 🤖 Assistant

Теперь вьюха настроек и i18n:


✏️ **Edit** `/home/almaz/self/taxdome_home/redmine/app/views/settings/_api.html.erb`

<sub>↳ result:</sub>
```
<tool_use_error>File has not been read yet. Read it first before writing to it.</tool_use_error>
```


📖 **Read** `/home/almaz/self/taxdome_home/redmine/app/views/settings/_api.html.erb`

<sub>↳ result:</sub>
```
1	<%= form_tag({:action => 'edit', :tab => 'api'}) do %>
2	
3	<div class="box tabular settings">
4	<p><%= setting_check_box :rest_api_enabled %></p>
5	
6	<p><%= setting_check_box :jsonp_enabled %></p>
7	</div>
8	
9	<%= submit_tag l(:button_save) %>
10	<% end %>
11
```


✏️ **Edit** `/home/almaz/self/taxdome_home/redmine/app/views/settings/_api.html.erb`

<sub>↳ result:</sub>
```
The file /home/almaz/self/taxdome_home/redmine/app/views/settings/_api.html.erb has been updated successfully. (file state is current in your context — no need to Read it back)
```


### 🤖 Assistant

Теперь i18n. Гляну контекст вокруг `setting_rest_api_enabled` и где живут `text_*`-хинты:


🔧 **Bash** — Locate i18n insertion points
```bash
cd /home/almaz/self/taxdome_home/redmine; grep -n "setting_rest_api_enabled\|setting_jsonp_enabled\|text_session_expiration_settings:" config/locales/en.yml
```

<sub>↳ result:</sub>
```
492:  setting_rest_api_enabled: Enable REST web service
508:  setting_jsonp_enabled: Enable JSONP support
1355:  text_session_expiration_settings: "Warning: changing these settings may expire the current sessions including yours."
```


📖 **Read** `/home/almaz/self/taxdome_home/redmine/config/locales/en.yml`

<sub>↳ result:</sub>
```
492	  setting_rest_api_enabled: Enable REST web service
```


📖 **Read** `/home/almaz/self/taxdome_home/redmine/config/locales/en.yml`

<sub>↳ result:</sub>
```
1355	  text_session_expiration_settings: "Warning: changing these settings may expire the current sessions including yours."
```


✏️ **Edit** `/home/almaz/self/taxdome_home/redmine/config/locales/en.yml`

<sub>↳ result:</sub>
```
The file /home/almaz/self/taxdome_home/redmine/config/locales/en.yml has been updated successfully. (file state is current in your context — no need to Read it back)
```


✏️ **Edit** `/home/almaz/self/taxdome_home/redmine/config/locales/en.yml`

<sub>↳ result:</sub>
```
The file /home/almaz/self/taxdome_home/redmine/config/locales/en.yml has been updated successfully. (file state is current in your context — no need to Read it back)
```


### 🤖 Assistant

Теперь тесты. Добавлю в `token_test.rb` и `user_test.rb`:


📖 **Read** `/home/almaz/self/taxdome_home/redmine/test/unit/user_test.rb`

<sub>↳ result:</sub>
```
884	  test "#find_by_api_key should return nil if no matching key is found" do
885	    assert_nil User.find_by_api_key('zzzzzzzzz')
886	  end
887	
888	  test "#find_by_api_key should return nil if the key is found for an inactive user" do
889	    user = User.generate!
890	    user.status = User::STATUS_LOCKED
891	    token = Token.create!(:action => 'api')
892	    user.api_token = token
893	    user.save
894	
895	    assert_nil User.find_by_api_key(token.value)
896	  end
897	
... (11 more lines truncated)
```


✏️ **Edit** `/home/almaz/self/taxdome_home/redmine/test/unit/user_test.rb`

<sub>↳ result:</sub>
```
The file /home/almaz/self/taxdome_home/redmine/test/unit/user_test.rb has been updated successfully. (file state is current in your context — no need to Read it back)
```


### 🤖 Assistant

Теперь `token_test.rb` — добавлю тест на `destroy_expired` для api-токенов с включённой настройкой:


✏️ **Edit** `/home/almaz/self/taxdome_home/redmine/test/unit/token_test.rb`

<sub>↳ result:</sub>
```
The file /home/almaz/self/taxdome_home/redmine/test/unit/token_test.rb has been updated successfully. (file state is current in your context — no need to Read it back)
```


### 🤖 Assistant

Теперь прогоню тесты:


🔧 **Bash** — Run token and user unit tests
```bash
bin/rails test test/unit/token_test.rb test/unit/user_test.rb 2>&1 | tail -30
```

<sub>↳ result:</sub>
```
Skipping LDAP tests.

Run options: --seed 12840

# Running:

.................................................................................................................................................................

Finished in 3.834291s, 41.9895 runs/s, 110.5811 assertions/s.
161 runs, 424 assertions, 0 failures, 0 errors, 0 skips
```


### 🤖 Assistant

Все зелёные. Прогоню тесты настроек/локалей (в Redmine есть проверка, что у каждой настройки есть label):


🔧 **Bash** — Run settings controller and i18n tests
```bash
cd /home/almaz/self/taxdome_home/redmine; bin/rails test test/functional/settings_controller_test.rb test/unit/lib/redmine/i18n_test.rb 2>&1 | tail -20
```

<sub>↳ result:</sub>
```
Run options: --seed 23006

# Running:

...............................................

Finished in 2.492733s, 18.8548 runs/s, 349.0145 assertions/s.
47 runs, 870 assertions, 0 failures, 0 errors, 0 skips
```


### 🤖 Assistant

Прогоним интеграционные тесты API-аутентификации, чтобы убедиться, что дефолт (0) ничего не ломает:


🔧 **Bash** — Run API authentication integration test
```bash
cd /home/almaz/self/taxdome_home/redmine; ls test/integration/api_test/ 2>/dev/null | head; echo "---"; bin/rails test test/integration/api_test/authentication_test.rb 2>&1 | tail -15
```

<sub>↳ result:</sub>
```
api_routing_test.rb
api_test.rb
attachments_test.rb
authentication_test.rb
custom_fields_attribute_test.rb
custom_fields_test.rb
disabled_rest_api_test.rb
enumerations_test.rb
files_test.rb
groups_test.rb
---

Run options: --seed 46809

... (6 more lines truncated)
```


### 🤖 Assistant

Добавлю интеграционный тест на 401 с протухшим ключом. Гляну структуру:


🔧 **Bash** — Inspect authentication integration test structure
```bash
cd /home/almaz/self/taxdome_home/redmine; grep -n "api_key\|def test\|class \|should_be_denied\|should.*succeed\|X-Redmine-API-Key\|with_settings" test/integration/api_test/authentication_test.rb | head -40
```

<sub>↳ result:</sub>
```
22:class Redmine::ApiTest::AuthenticationTest < Redmine::ApiTest::Base
27:  def test_api_should_deny_without_credentials
33:  def test_api_should_accept_http_basic_auth_using_username_and_password
41:  def test_api_should_deny_http_basic_auth_using_username_and_wrong_password
49:  def test_api_should_deny_http_basic_auth_if_twofa_is_active
58:  def test_api_should_accept_http_basic_auth_using_api_key
65:  def test_api_should_deny_http_basic_auth_using_wrong_api_key
72:  def test_api_should_accept_auth_using_api_key_as_parameter
79:  def test_api_should_deny_auth_using_wrong_api_key_as_parameter
86:  def test_api_should_accept_auth_using_api_key_as_request_header
89:    get "/users/current.xml", :headers => {'X-Redmine-API-Key' => token.value.to_s}
93:  def test_api_should_deny_auth_using_wrong_api_key_as_request_header
96:    get "/users/current.xml", :headers => {'X-Redmine-API-Key' => token.value.to_s}
100:  def test_api_should_trigger_basic_http_auth_with_basic_authorization_header
... (11 more lines truncated)
```


📖 **Read** `/home/almaz/self/taxdome_home/redmine/test/integration/api_test/authentication_test.rb`

<sub>↳ result:</sub>
```
86	  def test_api_should_accept_auth_using_api_key_as_request_header
87	    user = User.generate!
88	    token = Token.create!(:user => user, :action => 'api')
89	    get "/users/current.xml", :headers => {'X-Redmine-API-Key' => token.value.to_s}
90	    assert_response :ok
91	  end
92	
93	  def test_api_should_deny_auth_using_wrong_api_key_as_request_header
94	    user = User.generate!
95	    token = Token.create!(:user => user, :action => 'feeds') # not the API key
96	    get "/users/current.xml", :headers => {'X-Redmine-API-Key' => token.value.to_s}
97	    assert_response :unauthorized
98	  end
99
```


✏️ **Edit** `/home/almaz/self/taxdome_home/redmine/test/integration/api_test/authentication_test.rb`

<sub>↳ result:</sub>
```
The file /home/almaz/self/taxdome_home/redmine/test/integration/api_test/authentication_test.rb has been updated successfully. (file state is current in your context — no need to Read it back)
```


🔧 **Bash** — Run API authentication integration test
```bash
cd /home/almaz/self/taxdome_home/redmine; bin/rails test test/integration/api_test/authentication_test.rb 2>&1 | tail -12
```

<sub>↳ result:</sub>
```
Run options: --seed 22148

# Running:

....................

Finished in 1.745571s, 11.4576 runs/s, 17.7592 assertions/s.
20 runs, 31 assertions, 0 failures, 0 errors, 0 skips
```


### 🤖 Assistant

Все тесты зелёные (было 18, стало 20). Покажу итоговый diff:


🔧 **Bash** — Show diff of non-test changes
```bash
cd /home/almaz/self/taxdome_home/redmine; git diff --stat; echo "===== app diff ====="; git diff -- config/settings.yml app/models/token.rb app/models/user.rb app/views/settings/_api.html.erb config/locales/en.yml
```

<sub>↳ result:</sub>
```
app/models/token.rb                              |  2 +-
 app/models/user.rb                               |  3 ++-
 app/views/settings/_api.html.erb                 |  6 +++++
 config/locales/en.yml                            |  2 ++
 config/settings.yml                              |  6 +++++
 test/integration/api_test/authentication_test.rb | 18 +++++++++++++
 test/unit/token_test.rb                          | 25 ++++++++++++++++++
 test/unit/user_test.rb                           | 33 ++++++++++++++++++++++++
 8 files changed, 93 insertions(+), 2 deletions(-)
===== app diff =====
diff --git a/app/models/token.rb b/app/models/token.rb
index b98c6dbf3..006790613 100644
--- a/app/models/token.rb
+++ b/app/models/token.rb
... (77 more lines truncated)
```


### 🤖 Assistant

Готово, брателло. Реализовал **API key expiration** по образцу autologin/password_max_age — строго бэкенд + настройка + тесты, как договорились.

## Что сделано

| Файл | Изменение |
|------|-----------|
| `config/settings.yml` | Новая настройка `rest_api_key_max_age` (int, default `0` = бессрочно) |
| `app/models/token.rb` | `:api` action теперь экспайрится по настройке (с 0-guard → `nil` при выключенной) — включает крон-чистку `destroy_expired` |
| `app/models/user.rb` | `find_by_api_key` передаёт `validity_days` в `find_active_user` (с 0-guard) — **enforcement на каждый запрос** |
| `app/views/settings/_api.html.erb` | Селект в табе REST API (как `password_max_age`: disabled / 7 / 30 / 60 / 90 / 180 / 365 дней) + hint |
| `config/locales/en.yml` | `setting_rest_api_key_max_age` + `text_rest_api_key_max_age_info` |

## Тесты (все зелёные)
- `token_test.rb`: `destroy_expired` чистит протухшие api-токены при включённой настройке; `expired?` для api зависит от настройки.
- `user_test.rb`: `find_by_api_key` → `nil` для протухшего, user для свежего, и игнор экспирации при `0` (регрессия на обратную совместимость).
- `authentication_test.rb`: запрос с протухшим ключом → `401`, со свежим → `200`.

Прогнал `token_test`, `user_test`, `settings_controller_test`, `i18n_test`, `api_test/authentication_test` — **0 failures**.

## Ключевые дизайн-решения (для описания в патче на redmine.org)
1. **Обратная совместимость**: дефолт `0` = бессрочно → существующие инсталляции не ломаются.
2. **0-guard** для API (в отличие от autologin) — потому что api-токены существуют всегда, а не только при включённой фиче.
3. **Ретроактивность**: включение настройки инвалидирует ключи старше N дней (отсчёт от `created_on`) — это и есть цель безопасности, явно описано в hint.
4. Не трогал `find_token` (core-метод) — минимальный, локализованный дифф.

Коммит **не делал** — оставил на твоё ревью. Ветка: `feature/api-key-expiration`.

Скажи, если хочешь, чтобы я закоммитил, или добавил CHANGELOG / запись для документации API (`doc/` или changelog Redmine ведут отдельно — в ядре обычно нет, всё через redmine.org).


---

### 👤 User

прогнал все тесты, вроде норм: Finished in 294.817204s, 18.6115 runs/s, 84.0385 assertions/s.
5487 runs, 24776 assertions, 0 failures, 0 errors, 38 skips

You have skipped tests. Run with --verbose for details. - не меняй пока ничего!


### 🤖 Assistant

Отлично — 0 failures, 0 errors. 38 skips это штатное (LDAP и пр., они скипаются и без наших правок). Ничего не трогаю, жду дальнейших указаний. 👍


---

### 👤 User

прошелся по дифф, изменения минимальны и смотрится норм. Давай разобьем изменения по атомарным коммитам. Думаю так: 1) измения настроки settings.yml, rest_api_key_max_age и так далее 2) token.rb 3) user.rb 4) тесты. Ничего не упустил? по формату feat: ... в каждом коммите. Не меняй пока ничего!


### 🤖 Assistant

Прошёлся по списку — ничего критичного не упущено, но есть **два файла, которые ты явно не назвал** и которые надо куда-то приткнуть: `app/views/settings/_api.html.erb` (UI-селект) и `config/locales/en.yml` (label + hint). Логичнее всего они идут вместе с `settings.yml` — это один атомарный юнит «настройка целиком» (определение + UI + i18n). Думаю это и есть твоё «и так далее» в пункте 1.

Тогда разбивка:

| # | Коммит | Файлы |
|---|--------|-------|
| 1 | `feat: add rest_api_key_max_age setting` | `config/settings.yml`, `app/views/settings/_api.html.erb`, `config/locales/en.yml` |
| 2 | `feat: expire API tokens via Token cleanup` | `app/models/token.rb` |
| 3 | `feat: reject expired API keys on authentication` | `app/models/user.rb` |
| 4 | `feat: add tests for API key expiration` | `test/unit/token_test.rb`, `test/unit/user_test.rb`, `test/integration/api_test/authentication_test.rb` |

Пара замечаний по порядку и формату:

1. **Порядок 1→2→3→4 правильный** — он buildable: commit 2 и 3 читают `Setting.rest_api_key_max_age`, который появляется в commit 1. Если переставить — промежуточный коммит сослался бы на несуществующую настройку.

2. **Тонкость атомарности**: при таком разбиении коммиты 2 и 3 идут без тестов (тесты только в commit 4), т.е. промежуточные коммиты не проверяются in-place. Если хочешь чтобы *каждый* коммит был самодостаточно зелёным — альтернатива: тесты класть в коммит с их кодом (token-тесты → commit 2, user/integration → commit 3). Но твой вариант (тесты одним коммитом) — тоже валидный распространённый стиль, просто флагую trade-off.

3. **Формат `feat:`**: ок для 1-3. Для коммита с тестами по Conventional Commits каноничнее `test:`, но раз ты просишь `feat:` везде — оставлю `feat:`. Скажи, если хочешь `test:` для четвёртого.

Ничего не трогаю и не коммичу — жду твоего ОК (или правок по формулировкам/разбивке).


---

### 👤 User

да норм, для тестов можем написать test: ...


### 🤖 Assistant

Принято. Делаю 4 атомарных коммита в том порядке (buildable), `test:` для тестов.


🔧 **Bash** — Create 4 atomic commits
```bash
cd /home/almaz/self/taxdome_home/redmine
git add config/settings.yml app/views/settings/_api.html.erb config/locales/en.yml
git commit -q -m "feat: add rest_api_key_max_age setting

Add a global setting controlling how long REST API keys remain valid
(in days, 0 = never expire, the default for backward compatibility),
along with its admin UI in the REST API settings tab and i18n strings.

Co-Authored-By: Claude Opus 4.8 <noreply@anthropic.com>"
echo "--- commit 1 done ---"

git add app/models/token.rb
git commit -q -m "feat: expire API tokens via Token cleanup

Make the :api token action honor Setting.rest_api_key_max_age so that
Token.destroy_expired purges API keys older than the configured age.
A zero setting yields a nil validity_time, keeping keys non-expiring.

Co-Authored-By: Claude Opus 4.8 <noreply@anthropic.com>"
echo "--- commit 2 done ---"

git add app/models/user.rb
git commit -q -m "feat: reject expired API keys on authentication

Pass the configured validity period to Token.find_active_user in
User.find_by_api_key so expired API keys are rejected on every request,
not only purged by the periodic cleanup task.

Co-Authored-By: Claude Opus 4.8 <noreply@anthropic.com>"
echo "--- commit 3 done ---"

git add test/unit/token_test.rb test/unit/user_test.rb test/integration/api_test/authentication_test.rb
git commit -q -m "test: add tests for API key expiration

Cover Token.destroy_expired and Token#expired? for API tokens, the
User.find_by_api_key validity check (expired, valid, disabled), and
end-to-end API authentication returning 401 for an expired key.

Co-Authored-By: Claude Opus 4.8 <noreply@anthropic.com>"
echo "--- commit 4 done ---"
```

<sub>↳ result:</sub>
```
--- commit 1 done ---
--- commit 2 done ---
--- commit 3 done ---
--- commit 4 done ---
```


🔧 **Bash** — Verify commits and clean tree
```bash
cd /home/almaz/self/taxdome_home/redmine; git log --oneline -4; echo "--- working tree ---"; git status --short
```

<sub>↳ result:</sub>
```
b558f42a5 test: add tests for API key expiration
9191293cf feat: reject expired API keys on authentication
7b7f61741 feat: expire API tokens via Token cleanup
3a2063f46 feat: add rest_api_key_max_age setting
--- working tree ---
```


### 🤖 Assistant

Готово. 4 атомарных коммита, рабочее дерево чистое:

```
b558f42a5 test: add tests for API key expiration
9191293cf feat: reject expired API keys on authentication
7b7f61741 feat: expire API tokens via Token cleanup
3a2063f46 feat: add rest_api_key_max_age setting
```

Порядок buildable (настройка → token → user → тесты), у каждого коммита трейлер `Co-Authored-By`. Ветка `feature/api-key-expiration`.

Дальше по желанию: оформить патч для redmine.org (`git format-patch master --stdout > api-key-expiration.patch` — там принимают именно патчи в трекер, не PR). Скажи, если нужно сгенерить.


---

### 👤 User

можешь подсказать по шагам, как могу протестить фикс end-to-end вручную?


### 🤖 Assistant

Конечно. Гляну точное имя rake-таски для чистки токенов, чтобы дать корректную команду, и подскажу по шагам.


📖 **Read** `/home/almaz/self/taxdome_home/redmine/lib/tasks/redmine.rake`

<sub>↳ result:</sub>
```
30	    desc 'Updates attachment digests to SHA256'
31	    task :update_digests => :environment do
32	      Attachment.update_digests_to_sha256
33	    end
34	  end
35	
36	  namespace :tokens do
37	    desc 'Removes expired tokens.'
38	    task :prune => :environment do
39	      Token.destroy_expired
40	    end
41	  end
42	
43	  namespace :users do
... (1 more lines truncated)
```


### 🤖 Assistant

Rake-таска — `redmine:tokens:prune`. Вот пошаговый ручной e2e-тест. Ключевой трюк — нельзя ждать дни, поэтому «состариваем» токен через `created_on` в консоли.

## Подготовка

**1. Поднять сервер** (в отдельном терминале):
```bash
bin/rails server -e development
```

**2. Включить REST API и задать срок.** В браузере: *Administration → Settings → API*:
- поставить галку **Enable REST web service**;
- в новом селекте **Expire API keys after** выбрать, например, **30 days**;
- Save.

(или одной командой без UI:)
```bash
bin/rails runner 'Setting.rest_api_enabled = "1"; Setting.rest_api_key_max_age = "30"; puts "rest_api=#{Setting.rest_api_enabled} max_age=#{Setting.rest_api_key_max_age}"'
```

**3. Узнать API-ключ юзера** (возьмём admin, id=1):
```bash
bin/rails runner 'puts User.find(1).api_key'
```
Сохрани значение в переменную:
```bash
KEY=<вставь_ключ_сюда>
```

## Проверка enforcement (главный фикс)

**4. Свежий ключ работает → 200:**
```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  -H "X-Redmine-API-Key: $KEY" \
  http://localhost:3000/users/current.json
```
Ожидаем `200`.

**5. «Состарить» ключ за порог (40 дней назад при пороге 30):**
```bash
bin/rails runner 'User.find(1).api_token.update_column(:created_on, 40.days.ago); puts "aged"'
```
> `update_column` — чтобы не дёргать колбэки/`updated_on`.

**6. Тот же ключ теперь отбивается → 401:**
```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  -H "X-Redmine-API-Key: $KEY" \
  http://localhost:3000/users/current.json
```
Ожидаем `401`. ✅ Это и есть auth-time enforcement.

**7. Регрессия — выключить настройку, протухший ключ снова пускает:**
```bash
bin/rails runner 'Setting.rest_api_key_max_age = "0"'
curl -s -o /dev/null -w "%{http_code}\n" -H "X-Redmine-API-Key: $KEY" \
  http://localhost:3000/users/current.json
```
Ожидаем `200` (бессрочный режим, обратная совместимость). Потом верни `"30"` для шага 8.

## Проверка восстановления через UI

**8. Reset key.** В браузере: *My account* (правый верх) → блок **API access key** → **Reset**. Появится новый ключ с свежим `created_on`. Запрос с новым ключом → снова `200`.

## Проверка крон-чистки

**9. Таска `prune` удаляет протухшие, но не свежие:**
```bash
bin/rails runner '
  Setting.rest_api_key_max_age = "30"
  u1 = User.find(1); u1.api_key; u1.api_token.update_column(:created_on, 40.days.ago)
  before = Token.where(action: "api").count
  Rake.application.rake_require("tasks/redmine") rescue nil
  Token.destroy_expired
  puts "api tokens: #{before} -> #{Token.where(action: \"api\").count}"
'
```
или прямо таской:
```bash
bin/rails redmine:tokens:prune
```
Протухший api-токен исчезает, свежие остаются.

## Очистка после теста
```bash
bin/rails runner 'Setting.rest_api_key_max_age = "0"'
```

---

Самые важные шаги — **4 → 5 → 6** (200 на свежем, 401 на состаренном тем же ключом). Если хочешь, могу запустить эту проверку сам через `bin/rails runner` без поднятия HTTP-сервера (дёрнуть `User.find_by_api_key` напрямую с подменой `created_on`) — скажи.


---

### 👤 User

Протеестил по шагам, смотритмся неплохо: ➜  redmine git:(feature/api-key-expiration) bin/rails runner 'puts User.find(1).api_key'
REDACTED_LOCAL_DEV_API_KEY
➜  redmine git:(feature/api-key-expiration) KEY=REDACTED_LOCAL_DEV_API_KEY
➜  redmine git:(feature/api-key-expiration) curl -s -o /dev/null -w "%{http_code}\n" \
    -H "X-Redmine-API-Key: $KEY" \
    http://localhost:3000/users/current.json
  Ожидаем 200.

200
zsh: command not found: Ожидаем
➜  redmine git:(feature/api-key-expiration) bin/rails runner 'User.find(1).api_token.update_column(:created_on, 40.days.ago); puts "aged"'
aged
➜  redmine git:(feature/api-key-expiration) curl -s -o /dev/null -w "%{http_code}\n" \                                                    
    -H "X-Redmine-API-Key: $KEY" \
    http://localhost:3000/users/current.json
              

401
➜  redmine git:(feature/api-key-expiration) bin/rails runner 'Setting.rest_api_key_max_age = "0"'
➜  redmine git:(feature/api-key-expiration) curl -s -o /dev/null -w "%{http_code}\n" -H "X-Redmine-API-Key: $KEY" \
    http://localhost:3000/users/current.json
200. Крон пока не будем смотреть


### 🤖 Assistant

Отлично — все три ключевых сценария подтверждены вручную:

- ✅ свежий ключ → `200`
- ✅ состаренный за порог (тот же ключ) → `401` (auth-time enforcement работает)
- ✅ настройка выключена (`0`) → `200` (обратная совместимость)

(`command not found: Ожидаем` — это просто мой поясняющий текст попал в shell, безвредно.)

Фикс работает end-to-end. Юнит/интеграционные + ручная проверка сходятся.

Небольшой косметический момент на потом: у admin сейчас `created_on` так и стоит 40 дней назад (в dev это ни на что не влияет, т.к. настройка = 0). Если захочешь вернуть «как было» — просто Reset key в My account или
```bash
bin/rails runner 'User.find(1).api_token.update_column(:created_on, Time.now)'
```

Дальше, когда будешь готов оформлять в трекер redmine.org, могу сгенерить патч:
```bash
git format-patch master --stdout > api-key-expiration.patch
```
Скажи, если нужно — соберу и приложу описание задачи в формате, который там обычно ждут (Subject/Description + что меняет каждый коммит).


---

### 👤 User

такс и последнее. Patch делать не надо, не куда не будем пушать. 
Надо задокументировать все сделанное в SOLUTION.md в таком формате: Brief. Cover: approach, what's done, what's deferred, assumptions made, how to run and verify. Покажи драфт снчала тут, я гляну


### 🤖 Assistant

Вот драфт `SOLUTION.md` — глянь, потом запишу (пока не создаю файл):

---

```markdown
# API Key Expiration

Adds an optional, admin-configurable expiration for REST API keys.
Implements one slice of redmine.org #43881 (API auth strengthening:
scopes / token expiration / rate limiting).

## Approach

Reuse the existing `Token` infrastructure and mirror the established
`autologin` / `password_max_age` pattern instead of introducing a new
model or migration:

- A new global setting `rest_api_key_max_age` (days, `0` = never expire).
- Expiration is computed from `Token#created_on`, enforced in two places
  exactly like `autologin`:
  1. **Auth-time** — `User.find_by_api_key` passes the configured validity
     period to `Token.find_active_user`, so an expired key is rejected on
     every request (returns 401), not merely cleaned up later.
  2. **Cleanup** — the `:api` token action gets a `validity_time`, so the
     periodic `Token.destroy_expired` (rake `redmine:tokens:prune`) purges
     stale keys.

### Why not the bigger options
- **Scopes**: API-key auth bypasses Doorkeeper; would need a new scope
  model + per-controller enforcement. Hard to test E2E in scope.
- **Rate limiting**: needs a dependency (rack-attack) / cache store +
  route/threshold decisions. Non-deterministic to test.

## What's done

| File | Change |
|------|--------|
| `config/settings.yml` | New `rest_api_key_max_age` setting (int, default `0`) |
| `app/models/token.rb` | `:api` action expires per setting (0-guard → `nil`) |
| `app/models/user.rb` | `find_by_api_key` enforces expiry at auth-time (0-guard) |
| `app/views/settings/_api.html.erb` | Select in the REST API settings tab + hint |
| `config/locales/en.yml` | `setting_*` label + info text (English only) |
| `test/unit/token_test.rb` | `destroy_expired` / `expired?` for API tokens |
| `test/unit/user_test.rb` | `find_by_api_key`: expired / valid / disabled |
| `test/integration/api_test/authentication_test.rb` | 401 expired / 200 valid |

Delivered as 4 atomic commits: setting → token cleanup → auth enforcement → tests.

## What's deferred

- **Personal Access Tokens** (#43881 item 1): multiple named tokens per
  user, per-token expiry dates, SHA256 storage, last-used tracking, admin
  UI — needs a DB migration; out of scope here.
- **Per-token scopes**, **rate limiting**, **audit logging**, **CORS**,
  **granular endpoint control** — separate sub-tasks of #43881.
- **Atom/feeds key** expiration — same pattern could be applied later;
  left as `validity_time: nil`.
- **My account UX** — no expiry date shown next to the key (backend only).
- **i18n** — only `en.yml` updated; other locales left to translators
  (Redmine convention).

## Assumptions

- Default `0` (never expire) preserves backward compatibility — existing
  installs are unaffected until an admin opts in.
- The **0-guard** is required for API keys (unlike autologin): API tokens
  exist permanently once created, so a `0` setting must map to `nil`
  validity, otherwise all keys would read as expired.
- Enabling the setting is **retroactive**: keys older than N days (from
  `created_on`) immediately stop working. This is the intended security
  behavior and is documented in the setting's hint text. Users regenerate
  via the existing *My account → Reset* flow.
- Expiry is based on creation date, not last use (last-used tracking is
  the separate #43938).

## How to run & verify

### Tests
```bash
bin/rails test test/unit/token_test.rb \
               test/unit/user_test.rb \
               test/integration/api_test/authentication_test.rb
```
Full suite also green (`bin/rails test`).

### Manual E2E
1. Enable + set the limit:
   ```bash
   bin/rails runner 'Setting.rest_api_enabled = "1"; Setting.rest_api_key_max_age = "30"'
   ```
2. Get a key and call the API (expect `200`):
   ```bash
   KEY=$(bin/rails runner 'print User.find(1).api_key')
   curl -s -o /dev/null -w "%{http_code}\n" -H "X-Redmine-API-Key: $KEY" \
     http://localhost:3000/users/current.json
   ```
3. Age the key past the threshold, call again (expect `401`):
   ```bash
   bin/rails runner 'User.find(1).api_token.update_column(:created_on, 40.days.ago)'
   curl -s -o /dev/null -w "%{http_code}\n" -H "X-Redmine-API-Key: $KEY" \
     http://localhost:3000/users/current.json
   ```
4. Disable the setting, call again (expect `200`, backward compat):
   ```bash
   bin/rails runner 'Setting.rest_api_key_max_age = "0"'
   curl -s -o /dev/null -w "%{http_code}\n" -H "X-Redmine-API-Key: $KEY" \
     http://localhost:3000/users/current.json
   ```
5. Cleanup task (purges expired keys):
   ```bash
   bin/rails redmine:tokens:prune
   ```
```

---

Замечания:
- Положу в корень репо (`redmine/SOLUTION.md`). Ок?
- В шаге 2 поменял на `print User.find(1).api_key` (без перевода строки), чтобы `$(...)` корректно ловил ключ в переменную.
- Документировал только то, что реально сделано; «deferred» отражает остальные подзадачи #43881.

Скажи, если что-то добавить/убрать — или давай записываю как есть.


---

### 👤 User

в целом норм, только пару моментов: 1) How to run & verify - надо бы добавить setup часть для fresh clone перед тестами 2) Давай уберем (last-used tracking is the separate #43938) - тут она не по делу вообще. Покажи еще раз драфт


### 🤖 Assistant

Гляну, какие файлы для setup есть в репо, чтобы написать корректные шаги для fresh clone.


🔧 **Bash** — Check setup files for fresh clone instructions
```bash
cd /home/almaz/self/taxdome_home/redmine; ls config/database.yml* 2>/dev/null; echo "--- ruby/rails ---"; cat .ruby-version 2>/dev/null; grep -m1 "ruby " Gemfile 2>/dev/null; echo "--- generate_secret_token task? ---"; ls lib/tasks/ | grep -i secret; grep -rn "generate_secret_token\|secret_token" lib/tasks/*.rake 2>/dev/null | head
```

<sub>↳ result:</sub>
```
config/database.yml
config/database.yml.example
--- ruby/rails ---
ruby '>= 3.2.0', '< 3.5.0'
--- generate_secret_token task? ---
lib/tasks/deprecated.rake:29:deprecated_task :generate_session_store, :generate_secret_token
lib/tasks/initializers.rake:20:file 'config/initializers/secret_token.rb' do
lib/tasks/initializers.rake:21:  path = File.join(Rails.root, 'config', 'initializers', 'secret_token.rb')
lib/tasks/initializers.rake:27:# This file was generated by 'rake generate_secret_token', and should
lib/tasks/initializers.rake:43:task :generate_secret_token => ['config/initializers/secret_token.rb']
```


### 🤖 Assistant

Готово. Setup для fresh clone стандартный для Redmine (configure `database.yml` → создать/мигрировать тестовую БД; фикстуры грузятся самим тест-фреймворком). Вот обновлённый драфт целиком:

---

```markdown
# API Key Expiration

Adds an optional, admin-configurable expiration for REST API keys.
Implements one slice of redmine.org #43881 (API auth strengthening:
scopes / token expiration / rate limiting).

## Approach

Reuse the existing `Token` infrastructure and mirror the established
`autologin` / `password_max_age` pattern instead of introducing a new
model or migration:

- A new global setting `rest_api_key_max_age` (days, `0` = never expire).
- Expiration is computed from `Token#created_on`, enforced in two places
  exactly like `autologin`:
  1. **Auth-time** — `User.find_by_api_key` passes the configured validity
     period to `Token.find_active_user`, so an expired key is rejected on
     every request (returns 401), not merely cleaned up later.
  2. **Cleanup** — the `:api` token action gets a `validity_time`, so the
     periodic `Token.destroy_expired` (rake `redmine:tokens:prune`) purges
     stale keys.

### Why not the bigger options
- **Scopes**: API-key auth bypasses Doorkeeper; would need a new scope
  model + per-controller enforcement. Hard to test E2E in scope.
- **Rate limiting**: needs a dependency (rack-attack) / cache store +
  route/threshold decisions. Non-deterministic to test.

## What's done

| File | Change |
|------|--------|
| `config/settings.yml` | New `rest_api_key_max_age` setting (int, default `0`) |
| `app/models/token.rb` | `:api` action expires per setting (0-guard → `nil`) |
| `app/models/user.rb` | `find_by_api_key` enforces expiry at auth-time (0-guard) |
| `app/views/settings/_api.html.erb` | Select in the REST API settings tab + hint |
| `config/locales/en.yml` | `setting_*` label + info text (English only) |
| `test/unit/token_test.rb` | `destroy_expired` / `expired?` for API tokens |
| `test/unit/user_test.rb` | `find_by_api_key`: expired / valid / disabled |
| `test/integration/api_test/authentication_test.rb` | 401 expired / 200 valid |

Delivered as 4 atomic commits: setting → token cleanup → auth enforcement → tests.

## What's deferred

- **Personal Access Tokens** (#43881 item 1): multiple named tokens per
  user, per-token expiry dates, SHA256 storage, last-used tracking, admin
  UI — needs a DB migration; out of scope here.
- **Per-token scopes**, **rate limiting**, **audit logging**, **CORS**,
  **granular endpoint control** — separate sub-tasks of #43881.
- **Atom/feeds key** expiration — same pattern could be applied later;
  left as `validity_time: nil`.
- **My account UX** — no expiry date shown next to the key (backend only).
- **i18n** — only `en.yml` updated; other locales left to translators
  (Redmine convention).

## Assumptions

- Default `0` (never expire) preserves backward compatibility — existing
  installs are unaffected until an admin opts in.
- The **0-guard** is required for API keys (unlike autologin): API tokens
  exist permanently once created, so a `0` setting must map to `nil`
  validity, otherwise all keys would read as expired.
- Enabling the setting is **retroactive**: keys older than N days (from
  `created_on`) immediately stop working. This is the intended security
  behavior and is documented in the setting's hint text. Users regenerate
  via the existing *My account → Reset* flow.
- Expiry is based on creation date, not last use.

## How to run & verify

### Setup (fresh clone)
```bash
bundle install
cp config/database.yml.example config/database.yml   # then edit for your DB
RAILS_ENV=test bin/rails db:create db:migrate         # prepare the test DB
```
(For the manual E2E section below, also prepare the development DB and a
server: `bin/rails db:create db:migrate RAILS_ENV=development` then
`bin/rails server`. Fixtures are loaded automatically by the test suite.)

### Tests
```bash
bin/rails test test/unit/token_test.rb \
               test/unit/user_test.rb \
               test/integration/api_test/authentication_test.rb
```
Full suite also green (`bin/rails test`).

### Manual E2E
1. Enable + set the limit:
   ```bash
   bin/rails runner 'Setting.rest_api_enabled = "1"; Setting.rest_api_key_max_age = "30"'
   ```
2. Get a key and call the API (expect `200`):
   ```bash
   KEY=$(bin/rails runner 'print User.find(1).api_key')
   curl -s -o /dev/null -w "%{http_code}\n" -H "X-Redmine-API-Key: $KEY" \
     http://localhost:3000/users/current.json
   ```
3. Age the key past the threshold, call again (expect `401`):
   ```bash
   bin/rails runner 'User.find(1).api_token.update_column(:created_on, 40.days.ago)'
   curl -s -o /dev/null -w "%{http_code}\n" -H "X-Redmine-API-Key: $KEY" \
     http://localhost:3000/users/current.json
   ```
4. Disable the setting, call again (expect `200`, backward compat):
   ```bash
   bin/rails runner 'Setting.rest_api_key_max_age = "0"'
   curl -s -o /dev/null -w "%{http_code}\n" -H "X-Redmine-API-Key: $KEY" \
     http://localhost:3000/users/current.json
   ```
5. Cleanup task (purges expired keys):
   ```bash
   bin/rails redmine:tokens:prune
   ```
```

---

Изменения: добавил **Setup (fresh clone)** в начало «How to run & verify»; убрал упоминание #43938 в Assumptions (теперь просто «based on creation date, not last use»). Ок записывать в `redmine/SOLUTION.md`?


---

### 👤 User

насколько помню  database.yml надо было создатьь ДО bundle install и еще запускал bundle exec rake generate_secret_token. Можешь чекнуть?


### 🤖 Assistant

Хорошие вопросы — проверю по факту: зависит ли `bundle install` от `database.yml`, и нужен ли `generate_secret_token`.


🔧 **Bash** — Check Gemfile database.yml dependency and install docs
```bash
cd /home/almaz/self/taxdome_home/redmine
echo "===== Gemfile: database.yml dependency ====="
grep -n "database.yml\|database_file\|adapter\|mysql2\|pg\|sqlite" Gemfile | head -30
echo
echo "===== install doc (if any) ====="
ls doc/ 2>/dev/null | grep -i install; sed -n '1,80p' doc/INSTALL 2>/dev/null | grep -niA2 "database.yml\|bundle install\|secret_token\|generate_secret"
```

<sub>↳ result:</sub>
```
===== Gemfile: database.yml dependency =====
54:# Include database gems for the adapters found in the database
56:database_file = File.join(File.dirname(__FILE__), "config/database.yml")
57:if File.exist?(database_file)
58:  database_config = File.read(database_file)
62:  # So, process database.yml through ERB only if it contains ERB syntax
63:  # in the adapter setting. See https://www.redmine.org/issues/41749.
64:  if database_config.match?(/^ *adapter: *<%=/)
69:  adapters = database_config.scan(/^ *adapter: *(.*)/).flatten.uniq
70:  if adapters.any?
71:    adapters.each do |adapter|
72:      case adapter.strip
73:      when /mysql2/
74:        gem 'mysql2', '~> 0.5.0'
... (31 more lines truncated)
```


### 🤖 Assistant

Ты прав по обоим пунктам — подтверждено `Gemfile` и `doc/INSTALL`:

1. **`database.yml` до `bundle install`** — `Gemfile:56-94` читает `config/database.yml`, чтобы выбрать гем-адаптер (mysql2/pg/sqlite3). Без файла он варнит `"Please configure your config/database.yml first"` и не поставит адаптер. `doc/INSTALL` так и идёт: шаг 3 = настроить database.yml, шаг 4 = bundle install.
2. **`generate_secret_token`** — это шаг 5 в `doc/INSTALL`: `bundle exec rake generate_secret_token`.

Исправляю порядок в Setup-секции:

```markdown
### Setup (fresh clone)
```bash
cp config/database.yml.example config/database.yml   # configure FIRST: the Gemfile
                                                     # picks the DB adapter gem from it
bundle install
bundle exec rake generate_secret_token               # session store secret
RAILS_ENV=test bin/rails db:create db:migrate         # prepare the test DB
```
(For the manual E2E section below, also prepare the development DB and a
server: `bin/rails db:create db:migrate RAILS_ENV=development` then
`bin/rails server`. Fixtures are loaded automatically by the test suite.)
```

Остальное в драфте без изменений. Записываю `SOLUTION.md` с этой правкой?


---

### 👤 User

Да теперь норм, после правок можем записать в SOLUTION.md


📄 **Write** `/home/almaz/self/taxdome_home/redmine/SOLUTION.md`

<sub>↳ result:</sub>
```
File created successfully at: /home/almaz/self/taxdome_home/redmine/SOLUTION.md (file state is current in your context — no need to Read it back)
```


### 🤖 Assistant

Записал `SOLUTION.md` в корень репо.

Файл пока **не закоммичен** (рабочее дерево: один новый untracked-файл). Хочешь отдельным коммитом, например `docs: add SOLUTION.md`? Скажи — закоммичу, или оставлю как есть.


---

### 👤 User

на счет cp example кажется надо явно указать на sqlite чтоб работало без доп зависимостей


### 🤖 Assistant

Резонно — `database.yml.example` по умолчанию MySQL. Гляну, есть ли в нём готовый sqlite-блок, чтобы дать точную инструкцию.


🔧 **Bash** — Show sqlite section of database.yml.example
```bash
cd /home/almaz/self/taxdome_home/redmine; grep -niA6 "sqlite" config/database.yml.example
```

<sub>↳ result:</sub>
```
2:# Examples for PostgreSQL, SQLite3 and SQL Server can be found at the end.
3-# Line indentation must be 2 spaces (no tabs).
4-
5-production:
6-  adapter: mysql2
7-  # You can also use "trilogy", an adapter for MySQL-compatible servers.
8-  # adapter: trilogy
--
53:# SQLite3 configuration example
54-#production:
55:#  adapter: sqlite3
56:#  database: db/redmine.sqlite3
57-
58-# SQL Server configuration example
... (4 more lines truncated)
```


### 🤖 Assistant

Точно — sqlite-блок в примере закомментирован и только для `production`. Для тестов нужен `test:` (и `development:` для E2E). Чтобы реально завелось без MySQL/PG-зависимостей, проще написать минимальный sqlite-конфиг напрямую, а не `cp` + правка. Обновляю Setup-секцию:


✏️ **Edit** `/home/almaz/self/taxdome_home/redmine/SOLUTION.md`

<sub>↳ result:</sub>
```
The file /home/almaz/self/taxdome_home/redmine/SOLUTION.md has been updated successfully. (file state is current in your context — no need to Read it back)
```


### 🤖 Assistant

Обновил Setup: теперь явно создаётся sqlite-`database.yml` (для `development` и `test`) до `bundle install` — без внешнего DB-сервера и лишних адаптеров.

`SOLUTION.md` готов и пока не закоммичен. Сказать слово — закоммичу как `docs: add SOLUTION.md`.


---

### 👤 User

да норм, давай закоммитим


🔧 **Bash** — Commit SOLUTION.md
```bash
cd /home/almaz/self/taxdome_home/redmine
git add SOLUTION.md
git commit -q -m "docs: add SOLUTION.md

Document the API key expiration change: approach, what's done, what's
deferred, assumptions, and how to set up / run / verify.

Co-Authored-By: Claude Opus 4.8 <noreply@anthropic.com>"
git log --oneline -5; echo "--- status ---"; git status --short
```

<sub>↳ result:</sub>
```
726e75e00 docs: add SOLUTION.md
b558f42a5 test: add tests for API key expiration
9191293cf feat: reject expired API keys on authentication
7b7f61741 feat: expire API tokens via Token cleanup
3a2063f46 feat: add rest_api_key_max_age setting
--- status ---
```


### 🤖 Assistant

Закоммитил. Рабочее дерево чистое. Итоговая история ветки `feature/api-key-expiration`:

```
726e75e00 docs: add SOLUTION.md
b558f42a5 test: add tests for API key expiration
9191293cf feat: reject expired API keys on authentication
7b7f61741 feat: expire API tokens via Token cleanup
3a2063f46 feat: add rest_api_key_max_age setting
```

Всё готово, брателло. 5 атомарных коммитов: настройка → cleanup → auth-enforcement → тесты → документация.
