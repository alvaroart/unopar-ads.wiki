

Solução:

 `alvaro@mark43:~/unopar-ads$ git push -u origin master`

 To github.com:alvaroart/unopar-ads.git
  ! [rejected]        master -> master (fetch first)
 error: failed to push some refs to 'git@github.com:alvaroart/unopar-ads.git'
 hint: Updates were rejected because the remote contains work that you do
 hint: not have locally. This is usually caused by another repository pushing
 hint: to the same ref. You may want to first integrate the remote changes
 hint: (e.g., 'git pull ...') before pushing again.
 hint: See the 'Note about fast-forwards' in 'git push --help' for details.


  `git fetch origin master:tmp`

  `git rebase tmp`

  `git push origin HEAD:master`

  `git branch -D tmp`


 Retirado de: (https://stackoverflow.com/questions/28429819/rejected-master-master-fetch-first)