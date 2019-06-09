## Intro

Quiccban allows you to modify its responses in almost any command it has.


## List of responses

Responses that can be modified can be located at [ResponseService.cs](https://github.com/strangenesX/quiccban/blob/master/quiccban/quiccban/Services/ResponseService.cs#L22).


## Overwriting responses

To overwrite responses you need to create a JSON file named ``responses`` in the data folder (``data/responses.json``). The file is a JSON file and thus needs to follow its formatting rules. In the JSON file define the response name followed by it's value; for example to overwrite the response for a successful warn your JSON file would look like following:
```json
{
	"warn_success": "Warn success!"
}
```


## Response variables
Quiccban ships its responses with variables to help you make responses more readable. The following is a list of all responses which offer variables.

* ``history_no_cases``

	*  ``{0}`` - Target user in ``username#discriminator`` format.
	*  ``{1}`` - Target user in mention format.
	*  ``{2}`` - Optional variable. Has a value only when history is filtered by active cases.

* ``reason_success``

	*  ``{0}`` - ID of the target case.

* ``warn_success``

	*  ``{0}`` - Target user in ``username#discriminator`` format.
	*  ``{1}`` - Target user in mention format.

* ``unwarn_no_warns``

	*  ``{0}`` - Target user in ``username#discriminator`` format.
	*  ``{1}`` - Target user in mention format.

* ``unwarn_success``

	*  ``{0}`` - Target user in ``username#discriminator`` format.
	*  ``{1}`` - Target user in mention format.

* ``tempmute_success``


	*  ``{0}`` - Target user in ``username#discriminator`` format.
	*  ``{1}`` - Target user in mention format.
	*  ``{2}`` - Time period of the temporary mute.

* ``mute_success``


	*  ``{0}`` - Target user in ``username#discriminator`` format.
	*  ``{1}`` - Target user in mention format.


* ``user_already_muted``


	*  ``{0}`` - Target user in ``username#discriminator`` format.
	*  ``{1}`` - Target user in mention format.


* ``unmute_not_muted``


	*  ``{0}`` - Target user in ``username#discriminator`` format.
	*  ``{1}`` - Target user in mention format.

* ``unmute_success``


	*  ``{0}`` - Target user in ``username#discriminator`` format.
	*  ``{1}`` - Target user in mention format.

* ``kick_success``


	*  ``{0}`` - Target user in ``username#discriminator`` format.
	*  ``{1}`` - Target user in mention format.

* ``tempban_success``


	*  ``{0}`` - Target user in ``username#discriminator`` format.
	*  ``{1}`` - Target user in mention format.
	*  ``{2}`` - Time period of the temporary ban.


* ``ban_success``


	*  ``{0}`` - Target user in ``username#discriminator`` format.
	*  ``{1}`` - Target user in mention format.
