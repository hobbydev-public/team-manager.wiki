## Troubleshooting

1. If Idea uses wrong SSH key: https://gist.github.com/jexchan/2351996

## Lessons Learned
1. First it was decided to return compound model objects for API requests in a form of {status:XXX, data:XXX, ...}. But this is not great since Angular Resource is used on FE and it requires "clean" resource for all functionality features.
