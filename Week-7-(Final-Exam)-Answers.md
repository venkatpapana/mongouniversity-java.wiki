1. db.messages.aggregate([{$project:{From: '$headers.From', To:'$headers.To'}}, {$unwind: "$To"}, {$match: {"From": "andrew.fastow@enron.com", "To":"jeff.skilling@enron.com"  }}, { $group: { _id : null,  count : {$sum : 1} }} ])

