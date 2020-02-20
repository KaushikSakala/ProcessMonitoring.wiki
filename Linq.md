var seats = from sp in db.SeatingPatterns
                        join rs in db.ReservedSeats on sp.Id equals rs.AirLinesId into allSeats
                        from avail in allSeats.DefaultIfEmpty()
                        select new AvailableSeats()
                        {
                            SeatingPatternId = sp.Id,
                            IsSeatAvailable = avail == null ? true : false,
                            SeatNumber = sp.SeatNum,
                            RowNumber = sp.RowName,
                            Position = sp.Position
                        };
            var flightSeats = seats.Where(x => x.IsSeatAvailable).GroupBy(x => x.RowNumber);
            var count = flightSeats.Where(x => x.Count() > 3);
            var seatss = count.Select(x => x.ToList());