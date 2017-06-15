```
  test "should create recipe" do
    assert_difference('Recipe.count') do
puts "\n\n Body Response #{@body.response} \n\n"
      post recipes_url, params: { recipe: { name: "SOMEONE", summary: "Something Else", 
        description: "Something Else", prep_times: "90", servings_made: "3", user_id: "1"} }
    end

    assert_redirected_to recipe_path(Recipe.last)
  end
```
---
```
16:43:30 - INFO - Running: test/controllers/recipes_controller_test.rb
Run options: --guard --seed 57514
# Running:

E.

Finished in 0.423189s, 4.7260 runs/s, 2.3630 assertions/s.

  1) Error:
RecipesControllerTest#test_should_create_recipe:
ActionController::ParameterMissing: param is missing or the value is empty: recipe
    app/controllers/recipes_controller.rb:100:in `recipe_params'
    app/controllers/recipes_controller.rb:33:in `create'
    test/controllers/recipes_controller_test.rb:18:in `block (2 levels) in <class:RecipesControllerTest>'
    test/controllers/recipes_controller_test.rb:16:in `block in <class:RecipesControllerTest>'

2 runs, 1 assertions, 0 failures, 1 errors, 0 skips
```
---
```
--------------------------------------------
RecipesControllerTest: test_should_get_index
--------------------------------------------
Started GET "/recipes" for 127.0.0.1 at 2017-06-15 16:43:36 +0000
   (0.1ms)  SAVEPOINT active_record_1
  SQL (0.3ms)  INSERT INTO "users" ("username", "email", "admin", "last_sign_in_at", "current_sign_in_at", "last_sign_in_ip", "current_sign_in_ip", "sign_in_count", "created_at", "updated_at") VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)  [["username", "MYSTRING"], ["email", "Myemail@email.com"], ["admin", "t"], ["last_sign_in_at", "2017-06-15 16:43:36.493238"], ["current_sign_in_at", "2017-06-15 16:43:36.493238"], ["last_sign_in_ip", "127.0.0.1"], ["current_sign_in_ip", "127.0.0.1"], ["sign_in_count", 1], ["created_at", "2017-06-15 16:43:36.493997"], ["updated_at", "2017-06-15 16:43:36.493997"]]
   (0.1ms)  RELEASE SAVEPOINT active_record_1
Processing by RecipesController#index as HTML
  Rendered layouts/_parrallax.html.erb (0.3ms)
   (0.1ms)  SELECT COUNT(*) FROM "recipes"
  Recipe Load (0.1ms)  SELECT  "recipes".* FROM "recipes" LIMIT 5 OFFSET 0
  Style Exists (0.1ms)  SELECT  1 AS one FROM "styles" INNER JOIN "recipe_styles" ON "styles"."id" = "recipe_styles"."style_id" WHERE "recipe_styles"."recipe_id" = ? LIMIT 1  [["recipe_id", 298486374]]
  Ingredient Exists (0.1ms)  SELECT  1 AS one FROM "ingredients" WHERE "ingredients"."recipe_id" = ? LIMIT 1  [["recipe_id", 298486374]]
  Feed Exists (0.1ms)  SELECT  1 AS one FROM "feeds" INNER JOIN "recipe_feeds" ON "feeds"."id" = "recipe_feeds"."feed_id" WHERE "recipe_feeds"."recipe_id" = ? LIMIT 1  [["recipe_id", 298486374]]
  Preptime Exists (0.1ms)  SELECT  1 AS one FROM "preptimes" INNER JOIN "recipe_preptimes" ON "preptimes"."id" = "recipe_preptimes"."preptime_id" WHERE "recipe_preptimes"."recipe_id" = ? LIMIT 1  [["recipe_id", 298486374]]
   (0.1ms)  SELECT COUNT(*) FROM "likes" WHERE "likes"."recipe_id" = ? AND "likes"."like" = ?  [["recipe_id", 298486374], ["like", "t"]]
   (0.0ms)  SELECT COUNT(*) FROM "likes" WHERE "likes"."recipe_id" = ? AND "likes"."like" = ?  [["recipe_id", 298486374], ["like", "f"]]
  Style Exists (0.0ms)  SELECT  1 AS one FROM "styles" INNER JOIN "recipe_styles" ON "styles"."id" = "recipe_styles"."style_id" WHERE "recipe_styles"."recipe_id" = ? LIMIT 1  [["recipe_id", 980190962]]
  Ingredient Exists (0.1ms)  SELECT  1 AS one FROM "ingredients" WHERE "ingredients"."recipe_id" = ? LIMIT 1  [["recipe_id", 980190962]]
  Feed Exists (0.0ms)  SELECT  1 AS one FROM "feeds" INNER JOIN "recipe_feeds" ON "feeds"."id" = "recipe_feeds"."feed_id" WHERE "recipe_feeds"."recipe_id" = ? LIMIT 1  [["recipe_id", 980190962]]
  Preptime Exists (0.0ms)  SELECT  1 AS one FROM "preptimes" INNER JOIN "recipe_preptimes" ON "preptimes"."id" = "recipe_preptimes"."preptime_id" WHERE "recipe_preptimes"."recipe_id" = ? LIMIT 1  [["recipe_id", 980190962]]
   (0.1ms)  SELECT COUNT(*) FROM "likes" WHERE "likes"."recipe_id" = ? AND "likes"."like" = ?  [["recipe_id", 980190962], ["like", "t"]]
   (0.0ms)  SELECT COUNT(*) FROM "likes" WHERE "likes"."recipe_id" = ? AND "likes"."like" = ?  [["recipe_id", 980190962], ["like", "f"]]
  Rendered layouts/_carousel.html.erb (0.5ms)
  Rendered recipes/index.html.erb within layouts/application (103.6ms)
  Style Load (0.1ms)  SELECT "styles".* FROM "styles"
  Feed Load (0.1ms)  SELECT "feeds".* FROM "feeds"
  Preptime Load (0.1ms)  SELECT "preptimes".* FROM "preptimes"
   (0.3ms)  SELECT DISTINCT COUNT(DISTINCT "mailboxer_conversations"."id") FROM "mailboxer_conversations" INNER JOIN "mailboxer_notifications" ON "mailboxer_notifications"."conversation_id" = "mailboxer_conversations"."id" AND "mailboxer_notifications"."type" IN ('Mailboxer::Message') INNER JOIN "mailboxer_receipts" ON "mailboxer_receipts"."notification_id" = "mailboxer_notifications"."id" WHERE "mailboxer_notifications"."type" = 'Mailboxer::Message' AND "mailboxer_receipts"."mailbox_type" = ? AND "mailboxer_receipts"."trashed" = ? AND "mailboxer_receipts"."deleted" = ? AND "mailboxer_notifications"."type" = 'Mailboxer::Message' AND "mailboxer_receipts"."receiver_id" = ? AND "mailboxer_receipts"."receiver_type" = ? AND "mailboxer_receipts"."is_read" = ?  [["mailbox_type", "inbox"], ["trashed", "f"], ["deleted", "f"], ["receiver_id", 980190963], ["receiver_type", "User"], ["is_read", "f"]]
  Rendered layouts/_navigation2.html.erb (42.9ms)
  Rendered layouts/_messages.html.erb (0.5ms)
  Rendered layouts/_footer.html.erb (0.6ms)
Completed 200 OK in 166ms (Views: 162.7ms | ActiveRecord: 3.2ms)
   (0.2ms)  rollback transaction
```