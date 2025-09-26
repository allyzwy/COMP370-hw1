-	How big is the dataset?
ls -lh clean_dialog.csv
    file size: 4.7M

-	What’s the structure of the data? (i.e., what are the field and what are values in them)
head -n 1 clean_dialog.csv (can modify the int for nb of lines to show)
    "title","writer","pony","dialog"

-	How many episodes does it cover?
cut -d',' -f2 clean_dialog.csv | sort | uniq | wc -l
    67 episodes

-	During the exploration phase, find at least one aspect of the dataset that is unexpected – meaning that it seems like it could create issues for later analysis.


# for line percentage, commands to run:
Get total number of spoken lines:
TOTAL=$(tail -n +2 clean_dialog.csv | wc -l)

Extract counts for the 5 ponies and redirect into a csv file with headers:
{
  echo "pony_name,total_line_count,percent_all_lines"
  for pony in "Twilight Sparkle" "Rarity" "Pinkie Pie" "Rainbow Dash" "Fluttershy"
  do
    COUNT=$(csvtool col 3 clean_dialog.csv | grep -x -c "$pony")
    PERCENT=$(echo "scale=4; $COUNT / $TOTAL * 100" | bc)
    echo "$pony,$COUNT,$PERCENT"
  done
} > Line_percentages.csv
