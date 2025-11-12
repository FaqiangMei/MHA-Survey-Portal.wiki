# FAQ

**Q: How do I reset the database?**  
A: `docker-compose exec web rails db:reset`

**Q: How do I run tests?**  
A: `docker-compose exec web rails test`

**Q: Where are environment variables set?**  
A: See [Local Environment Variables](Local-Environment-Variables.md) for instructions on using encrypted credentials, `.env`, and shell exports.

**Q: What is the backup and recovery process?**  
A: Review [Backup Plan](Backup-Plan.md) for policy details and [System Administration](System-Administration.md) for day-to-day procedures.

**Q: How do I add a new dependency?**  
A: Add to `Gemfile`, then rebuild with `docker-compose build`

**Q: How do I contribute?**  
A: See the [Contributing](Contributing.md) page

**Q: Who do I contact for help?**  
A: [List maintainers or contact info]
