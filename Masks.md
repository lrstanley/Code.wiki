Codes new module, moderation.py and the future ignore/block module for Code will support the generic banmask flags.

This means that things like the below will be allowed to be used to mute, kick, voice, ban, etc, users:

   * `Test!test@*`
   * `test!*@*`
   * `*!test@*`
   * `*!test@test.com`
   * `*!*@test.com`
   * `*!*@*`
   * `*@host`
   * `user!ident@hostname.com`
   * `us*r!ide*@*name.com`
   * `_etc..._`