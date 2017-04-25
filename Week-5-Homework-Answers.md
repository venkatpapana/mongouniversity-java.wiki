5.1
db.posts.aggregate([{$unwind: "$comments"}, {$group: {_id:"$comments.author", comments: {$sum: 1}}}, {$sort: {comments: -1}}]) <br>
Ans: Elizabet Kleine

5.2
db.zips.aggregate([{"$group": {_id: {state:"$state", city: "$city"}, population: {$sum: "$pop"}}}, {$match: {population: {$gt: 25000}, "_id.state": {$in: ["CA", "NY"]}}}, {$group: {_id: null, avg_population: {$avg: "$population"}}}])<br>
Ans: 44805

5.3
db.grades.aggregate([{$unwind: "$scores"}, {$match: {"scores.type": {$nin: ["quiz"]}}}, {$group: {_id:{cid: "$class_id", sid: "$student_id"}, score: {$avg: "$scores.score"}}},  {$group: {_id: "$_id.cid", score: {$avg: "$score"}}}, {$sort: {score: 1}}])<br>
Ans: 1

5.4
db.zips.aggregate([{$project: {_id:0, first_char: {$substr : ["$city",0,1]}, pop: 1}}, {$match: {first_char: {$in: ["B", "D", "O", "G", "N", "M"]}}},{$group: {_id: null, pop: {$sum: "$pop"}}}]);<br>
Ans: 76394871