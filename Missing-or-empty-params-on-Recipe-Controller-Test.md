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
------------------------------------------------
RecipesControllerTest: test_should_create_recipe
------------------------------------------------
   (0.2ms)  SELECT COUNT(*) FROM "recipes"
Started POST "/recipes" for 127.0.0.1 at 2017-06-15 19:18:51 +0000
   (0.1ms)  SAVEPOINT active_record_1
  SQL (0.3ms)  INSERT INTO "users" ("username", "email", "admin", "last_sign_in_at", "current_sign_in_at", "last_sign_in_ip", "current_sign_in_ip", "sign_in_count", "created_at", "updated_at") VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)  [["username", "MYSTRING"], ["email", "Myemail@email.com"], ["admin", "t"], ["last_sign_in_at", "2017-06-15 19:18:51.627108"], ["current_sign_in_at", "2017-06-15 19:18:51.627108"], ["last_sign_in_ip", "127.0.0.1"], ["current_sign_in_ip", "127.0.0.1"], ["sign_in_count", 1], ["created_at", "2017-06-15 19:18:51.628278"], ["updated_at", "2017-06-15 19:18:51.628278"]]
   (0.1ms)  RELEASE SAVEPOINT active_record_1
Processing by RecipesController#create as HTML
  Parameters: {"params"=>{"recipe"=>{"name"=>"SOMEONE", "summary"=>"Something Else", "description"=>"Something Else", "prep_times"=>"90", "servings_made"=>"3", "user_id"=>"1"}}}
  User Load (0.2ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT 1  [["id", 980190963]]
Completed 400 Bad Request in 27ms (ActiveRecord: 0.2ms)
   (0.2ms)  rollback transaction
   (0.0ms)  begin transaction
```