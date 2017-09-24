# Liking all posts in a thread

### 1. Create a list of posts of a thread

    ./ostposts.py -u "<login>" -p "<password>" -f "upl" -v 3 <threadid> >posts

### 2. Remove the posts already liked and the posts from yourself

    grep -v '[1x]$' <posts >posts-not-liked

### 3. (Optional) Remove posts from some users

    cat posts-not-liked | grep -v '^<userid1> ' | grep -v '^<userid2> ' | ... >posts-clean

### 4. Keep only the post ids and remove all other information

    cut -d' ' -f2 <posts-clean >posts-final

### 5. (Optional) Split the list of post ids so you can run the like tool in parallel

    split -l $(( $( wc -l < posts-final ) / 4 + 1 )) posts-final posts-final-

### 6. Like the posts

If you don't want to run the tool in parallel:

    ./osplike.py -u "<login>" -p "<password>" -i <posts-final -v 3 > >(tee -a stdout.log) 2> >(tee -a stderr.log >&2)

Parallel mode can make things faster:

    ./osplike.py -u "<login>" -p "<password>" -i <posts-final-aa -v 3 > >(tee -a stdout1.log) 2> >(tee -a stderr1.log >&2) &
    ./osplike.py -u "<login>" -p "<password>" -i <posts-final-ab -v 3 > >(tee -a stdout2.log) 2> >(tee -a stderr2.log >&2) &
    ./osplike.py -u "<login>" -p "<password>" -i <posts-final-ac -v 3 > >(tee -a stdout3.log) 2> >(tee -a stderr3.log >&2) &
    ./osplike.py -u "<login>" -p "<password>" -i <posts-final-ad -v 3 > >(tee -a stdout4.log) 2> >(tee -a stderr4.log >&2) &
    wait