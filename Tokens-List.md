maria-dice doesn't do any fancy formatting for you. Instead, its output is an array of tokens that represent what happened when the dice were rolled. The tokens come in four forms:

[[Group Token]]

A group token is created when you use { and } to explicitly create a grouping. It is the most advanced type of token that can be created. Its `type` is set to `group` and it has an abbreviated version of the [[Roll Group Token]]'s `configuration` variable, since groups don't support all of the options that a normal roll does. It has a `children` array which can contain any of the types of elements here, including other [[Group Token]]s. It also has a `numericValue` field which is the value of this group if that is all that you care about. It also has a `rejected` field that is either null, if this node is kept in the result set, or is set to a string that tells you why it was rejected.

[[Math Token]]

This badly-named token (it may be renamed before official release) is what I use for +, -, ",", and so forth. They are symbols that don't MEAN that much to you at the end of the day. You should see these tokens only rarely, and I am working toward making you never see them.

[[Raw Number Token]]

This is a token that represents just a number. For instance, if someone rolls `1d20 + 5`. Its type is set to `raw-number`, it has a `numericValue` and a `rejected`.

[[Roll Group Token]]
