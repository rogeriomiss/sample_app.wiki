# Exercises 6.1.1
1. Rails uses a file called schema.rb in the db/ directory to keep track of the structure of the database (called the schema, hence the filename). Examine your local copy of db/schema.rb and compare its contents to the migration code in Listing 6.2.
```
>> file schema.rb
ActiveRecord::Schema.define(version: 20170920014542) do

  create_table "users", force: :cascade do |t|
    t.string "name"
    t.string "email"
    t.datetime "created_at", null: false
    t.datetime "updated_at", null: false
  end

end

>> file db/migrate/[timestamp]_create_users.rb 
class CreateUsers < ActiveRecord::Migration[5.0]
  def change
    create_table :users do |t|
      t.string :name
      t.string :email

      t.timestamps
    end
  end
end

```
2. Most migrations (including all the ones in this tutorial) are reversible, which means we can “migrate down” and undo them with a single command, called db:rollback:
  $ rails db:rollback
After running this command, examine db/schema.rb to confirm that the rollback was successful. (See Box 3.1 for another technique useful for reversing migrations.) Under the hood, this command executes the drop_table command to remove the users table from the database. The reason this works is that the change method knows that drop_table is the inverse of create_table, which means that the rollback migration can be easily inferred. In the case of an irreversible migration, such as one to remove a database column, it is necessary to define separate up and down methods in place of the single change method. Read about migrations in the Rails Guides for more information.
```
>> after executing command rails db:rollback deleted the schema.rb file structure
```
3. Re-run the migration by executing rails db:migrate again. Confirm that the contents of db/schema.rb have been restored.
```
>> After executing command, the schema.rb file structure was created again.
```
# Exercises 6.1.2
1. In a Rails console, use the technique from Section 4.4.4 to confirm that User.new is of class User and inherits from ApplicationRecord.
```
irb(main):002:0> User.new.class.superclass
=> ApplicationRecord(abstract)
```
2. Confirm that ApplicationRecord inherits from ActiveRecord::Base.
```
irb(main):003:0> User.new.class.superclass.superclass
=> ActiveRecord::Base
```
# Exercises 6.1.3
1. Confirm that user.name and user.email are of class String.
```
irb(main):004:0> User.name.class
=> String
irb(main):005:0> User.email.class
=> String
```
2. Of what class are the created_at and updated_at attributes?
```
irb(main):006:0> User.created_at.class
=> ActiveSupport::TimeWithZone
irb(main):007:0> User.updated_at.class
=> ActiveSupport::TimeWithZone
```
# Exercises 6.1.4
1. Find the user by name. Confirm that find_by_name works as well. (You will often encounter this older style of find_by in legacy Rails applications.)
```
irb(main):009:0> User.find_by_name("Rogerio")
  User Load (0.3ms)  SELECT  "users".* FROM "users" WHERE "users"."name" = ? LIMIT ?  [["name", "Rogerio"], ["LIMIT", 1]]
=> #<User id: 1, name: "Rogerio", email: "rogeriomiss@gmail.com", created_at: "2017-09-20 02:35:26", updated_at: "2017-09-20 02:35:26">
irb(main):010:0> 
```
2. For most practical purposes, User.all acts like an array, but confirm that in fact it’s of class User::ActiveRecord_Relation.
```
irb(main):011:0> User.all.class
=> User::ActiveRecord_Relation
```
3. Confirm that you can find the length of User.all by passing it the length method (Section 4.2.3). Ruby’s ability to manipulate objects based on how they act rather than on their formal class type is called duck typing, based on the aphorism that “If it looks like a duck, and it quacks like a duck, it’s probably a duck.”
```
irb(main):014:0> User.all.length
  User Load (0.4ms)  SELECT "users".* FROM "users"
=> 2
```
# Exercises 6.1.5
1. Update the user’s name using assignment and a call to save.
```
irb(main):016:0> user.name
=> "Rogerio"
irb(main):017:0> user.name = "Rogerio Miss"
=> "Rogerio Miss"
irb(main):018:0> user.save
   (0.2ms)  begin transaction
  SQL (0.6ms)  UPDATE "users" SET "name" = ?, "updated_at" = ? WHERE "users"."id" = ?  [["name", "Rogerio Miss"], ["updated_at", "2017-09-20 02:55:56.476831"], ["id", 1]]
   (5.5ms)  commit transaction
=> true
```
2. Update the user’s email address using a call to update_attributes.
```
irb(main):019:0> user.update_attribute(:email, "rogerio@gmail.com")
   (0.2ms)  begin transaction
  SQL (0.4ms)  UPDATE "users" SET "email" = ?, "updated_at" = ? WHERE "users"."id" = ?  [["email", "rogerio@gmail.com"], ["updated_at", "2017-09-20 02:57:46.012782"], ["id", 1]]
   (5.2ms)  commit transaction
=> true
```
3. Confirm that you can change the magic columns directly by updating the created_at column using assignment and a save. Use the value 1.year.ago, which is a Rails way to create a timestamp one year before the present time.
```
irb(main):020:0> user.created_at
=> Wed, 20 Sep 2017 02:35:26 UTC +00:00
irb(main):021:0> user.created_at = 1.year.ago
=> Tue, 20 Sep 2016 02:59:05 UTC +00:00
irb(main):022:0> user.save
   (0.2ms)  begin transaction
  SQL (0.6ms)  UPDATE "users" SET "created_at" = ?, "updated_at" = ? WHERE "users"."id" = ?  [["created_at", "2016-09-20 02:59:05.002798"], ["updated_at", "2017-09-20 02:59:10.132975"], ["id", 1]]
   (5.3ms)  commit transaction
=> true
```
# Exercises 6.2.1
1. In the console, confirm that a new user is currently valid.
```
irb(main):001:0> user = User.new
=> #<User id: nil, name: nil, email: nil, created_at: nil, updated_at: nil>
irb(main):002:0> user.valid?
=> true
```
2. Confirm that the user created in Section 6.1.3 is also valid.
```
its valid
```
# Exercises 6.2.2
1. Make a new user called u and confirm that it’s initially invalid. What are the full error messages?
```
irb(main):001:0> u = User.new
=> #<User id: nil, name: nil, email: nil, created_at: nil, updated_at: nil>
irb(main):002:0> u.valid?
=> false

irb(main):003:0> u.errors.full_messages
=> ["Name can't be blank", "Email can't be blank"]
```
2. Confirm that u.errors.messages is a hash of errors. How would you access just the email errors?
```
irb(main):005:0> u.errors.messages
=> {:name=>["can't be blank"], :email=>["can't be blank"]}

irb(main):006:0> u.errors.messages[:email]
=> ["can't be blank"]
```
# Exercises 6.2.3
1. Make a new user with too-long name and email and confirm that it’s not valid.
```
irb(main):001:0> user = User.new
=> #<User id: nil, name: nil, email: nil, created_at: nil, updated_at: nil>
irb(main):002:0> user.name = "a" * 51
=> "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
irb(main):003:0>  user.email = "a" * 51 + "@example.com"
=> "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa@example.com"
irb(main):004:0> user.valid?
=> false
```
2. What are the error messages generated by the length validation?
```
irb(main):005:0> user.errors.full_messages
=> ["Name is too long (maximum is 50 characters)"]
```
# Exercises 6.2.4