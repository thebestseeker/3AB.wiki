for Nq = [8 6 4 2]
    x_Nq = round( x*2^(Nq-1) ) / 2^(Nq-1);
    Ps = mean( abs(x).^2 );
    Pn = mean( abs( x- x_Nq ).^2 );
    SQNR = 10*log10( Ps / Pn );
    fprintf( '%d bit : SQNR = %f dB \n', Nq, SQNR );
        sound( x_Nq, Fs );
        pause(5)
end

