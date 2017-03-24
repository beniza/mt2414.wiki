Below are the curl commands to test the code (on your local server. assuming that gunicorn is running on port 8000)

### Authentication
> $ curl -X POST http://127.0.0.1:8000/v1/auth -d "username=email@gmail.com" -d "password=111111"

     {"access_token":"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJiaWpvYjg5QGdtYWlsLmNvbSJ9.RX_rx24v1uhzRv5FypR1X7QlyALUPvHSg1q6OUFtGos"}

### To submit source
> $ curl -X POST http://127.0.0.1:8000/v1/sources -d '{"language":"XYZ", "content":{"GEN":"\\id GEN\n\\c 1\n\\p\n\\v 1 In the beginning God created the heavens and the earth.\n\\v 2 And the earth was without form and was void form.", "EXO":"\\id EXO\n\\c 1\n\\p\n\\v 1 Now these are the names of the children of Israel, which came to Egypt; every man and his household came with Jacob\n\\v 2 Reuben, Simeon, Levi, and Judah", "LEV":"\\id LEV\n\\c 1\n\\p\n\\v 1 And the Lord called unto Moses, and spake unto him out of the tabernacle of the congregation, saying,\n\\v 2 Speak unto the children of Israel"}}' -H "Authorization:bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJiaWpvYjg5QGdtYWlsLmNvbSJ9.RX_rx24v1uhzRv5FypR1X7QlyALUPvHSg1q6OUFtGos"

    {}

### To get tokenwords
> $ curl -H "Authorization:bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJiaWpvYjg5QGdtYWlsLmNvbSJ9.RX_rx24v1uhzRv5FypR1X7QlyALUPvHSg1q6OUFtGos" http://127.0.0.1:8000/v1/tokenwords/XYZ

    {"tokenwords": "[{'msgstr': '', 'msgid': 'In'}, {'msgstr': '', 'msgid': '\\\\c'}, {'msgstr': '', 'msgid': '.'}, {'msgstr': '', 'msgid': '\\\\id'}, {'msgstr': '', 'msgid': 'GEN'}, {'msgstr': '', 'msgid': 'heavens'}, {'msgstr': '', 'msgid': 'earth'}, {'msgstr': '', 'msgid': 'without'}, {'msgstr': '', 'msgid': '1'}, {'msgstr': '', 'msgid': 'God'}, {'msgstr': '', 'msgid': 'void'}, {'msgstr': '', 'msgid': '\\\\p'}, {'msgstr': '', 'msgid': '\\\\v'}, {'msgstr': '', 'msgid': 'was'}, {'msgstr': '', 'msgid': 'and'}, {'msgstr': '', 'msgid': 'And'}, {'msgstr': '', 'msgid': 'created'}, {'msgstr': '', 'msgid': 'beginning'}, {'msgstr': '', 'msgid'

#### To translate 
> $ curl -H "Authorization:bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJiaWpvYjg5QGdtYWlsLmNvbSJ9.RX_rx24v1uhzRv5FypR1X7QlyALUPvHSg1q6OUFtGos" http://127.0.0.1:8000/v1/translations -d '{"sourcelang":"XYZ", "tokenwords": "[{'msgstr': 'Ni', 'msgid': 'In'}, {'msgstr': '\\\\c', 'msgid': '\\\\c'}, {'msgstr': '.', 'msgid': '.'}, {'msgstr': '\\\\id', 'msgid': '\\\\id'}, {'msgstr': 'GEN', 'msgid': 'GEN'}, {'msgstr': 'seavenh', 'msgid': 'heavens'}, {'msgstr': 'harte', 'msgid': 'earth'}, {'msgstr': 'tithow', 'msgid': 'without'}, {'msgstr': '1', 'msgid': '1'}, {'msgstr': 'God', 'msgid': 'God'}, {'msgstr': 'doiv', 'msgid': 'void'}, {'msgstr': '\\\\p', 'msgid': '\\\\p'}, {'msgstr': '\\\\v', 'msgid': '\\\\v'}, {'msgstr': 'saw', 'msgid': 'was'}, {'msgstr': 'dna', 'msgid': 'and'}, {'msgstr': 'dnA', 'msgid': 'And'}, {'msgstr': 'dreatec', 'msgid': 'created'}, {'msgstr': 'geginninb', 'msgid': 'beginning'}, {'msgstr': 'eht', 'msgid': 'the'}, {'msgstr': 'morf', 'msgid': 'form'}, {'msgstr': '2', 'msgid': '2'}]"}'


